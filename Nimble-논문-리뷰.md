Nimble 본문: https://arxiv.org/abs/2012.02732
## Nimble 개요
효과적인 GPU 스케줄링을 통해 학습 및 추론 성능을 향상시킨 딥러닝 실행 엔진입니다. 

## 기존 딥러닝 프레임워크의 문제점
### 1) Single GPU Stream
어떤 프레임워크는 single stream만을 사용해서 GPU 자원을 충분히 활용하지 못합니다.

### 2) High Scheduling Overhead & Non-Parallel GPU Task Execution
CPU에서 GPU task submission이 순차적으로 일어나고, 각 submission 사이에 scheduling overhead가 끼어 있어서 GPU의 Idle Time 비율이 높습니다. (본문 Figure 3 참조)

## Nimble이 제시한 해결 방안
### 1) Stream Assignment Algorithm 
Single GPU stream을 사용하는 DL model의 computation graph를 수정해서 multiple GPU stream을 활용하도록 합니다.  
단, GPU task 사이의 의존성이 지켜지도록 stream을 할당하고 필요한 곳에 synchronization routine을 삽입합니다. 

### 2) Ahead-of-time Scheduling
딥러닝 학습 및 추론 과정은 정해진 GPU task를 계속 반복한다는 사실을 활용해서 불필요한 scheduling overhead를 제거합니다.  
학습 및 추론의 최초 1회 iteration에서는 Stream Assignment Algorithm에서 만들어진 computation graph대로 GPU Task를 submit하면서 [CUDA Graph](https://developer.nvidia.com/blog/cuda-graphs/)에 기록합니다. CUDA Graph에는 scheduling overhead는 제외된 채로 GPU에서 일어난 computation만이 기록됩니다. 이 과정을 `pre-run`이라고 합니다.  
다음 iteration부터는 기록된 CUDA Graph를 그대로 replay합니다.  
따라서 scheduling overhead는 pre-run 단계에서 한 번만 발생합니다.  

## General CUDA Application scheduling에 관해 고민해본 점들
1. 딥러닝의 경우 정해진 워크로드가 계속 반복되는 특성이 있어서 scheduling 결과를 재활용할 수 있지만, general CUDA application은 그런 보장이 없음
2. Profiling 전략  
2-1. Dynamic profiling: [CUPTI](https://docs.nvidia.com/cupti/index.html)를 사용해서 app 런타임 초기에 살짝만 profiling해보고 나머지 런타임도 비슷한 패턴일거라고 가정하고 최적의 GI(GPU Instance)로 옮기기  
2-2. Static profiling: app 런타임 이전에 binary 파일을 분석해서 처음부터 최적의 GI를 선택한 후에 실행하기 (branch때문에 정확도가 떨어질 가능성은 없는지?)  
3. Scheduling 단위  
3-1. Kernel 단위 scheduling: App의 kernel submission API를 hooking해서 kernel 단위로 GI 할당 (app이 의도한 kernel submission 방식이 보존되지 않을 수 있음)  
3-2. App 단위 scheduling: App 내부의 kernel submission 방식은 보존하고 app 단위로 GI 할당  
3-3. Kernel launch api에서 GI를 선택할 수 있을 줄 알았는데, 아직은 지원 안함.. App 단위 스케줄링으로 할 수 밖에 없는듯
