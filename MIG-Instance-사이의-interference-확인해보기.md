# 2022.01.18.
여러 개의 MIG instance가 동시에 memory intensive task를 수행할 때,  
instance 사이의 resource isolation이 이상적으로 이루어지는지 확인하는 실험을 해보려고 합니다. 

## 실험 설계
1. A100 GPU에 7개의 1g.5gb 인스턴스를 할당합니다. 
2. 하나의 1g.5gb instance에서 행렬곱 kernel을 실행하고 시간을 측정합니다.  
3. 여섯 개의 1g.5gb instance 각각에서 행렬곱을 계속 반복하는 kernel을 실행합니다. 행렬의 크기는 2번 단계에서와 같게 조절합니다. 
4. 나머지 하나의 1g.5gb instance에서 2번 단계와 마찬가지로 행렬곱 kernel을 실행하고 시간을 측정합니다. 
5. 2번 단계와 4번 단계에서 측정한 시간을 비교합니다. 

## 실험 결과
### 1. 행렬이 충분히 커서 instance별 memory를 가득 채우는 경우 
Nsight Compute 분석 결과
![](https://github.com/HongBeenKim/gpu-analysis/blob/main/image/mem_profile.png)  

2번 단계와 4번 단계에서 측정한 시간은 각각 `39921 ms` 와 `39993 ms` 입니다.  
뚜렷한 차이는 확인되지 않습니다. 

### 2. 행렬이 비교적 작은 경우
Nsight Compute 분석 결과  
![](https://github.com/HongBeenKim/gpu-analysis/blob/main/image/mem_profile_small.png)  

2번 단계와 4번 단계에서 측정한 시간은 각각 `220 ms` 와 `155 ms` 입니다.  
다른 instance가 함께 실행되고 있을 때 오히려 latency가 짧게 나타납니다. 
  
