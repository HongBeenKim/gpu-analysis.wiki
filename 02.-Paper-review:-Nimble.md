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
