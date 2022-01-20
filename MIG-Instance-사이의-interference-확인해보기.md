# 2022.01.18.
여러 개의 MIG instance가 동시에 memory intensive task를 수행할 때,  
instance 사이의 resource isolation이 이상적으로 이루어지는지 확인하는 실험을 해보려고 합니다. 

## 실험 설계
1. A100 GPU에 7개의 1g.5gb 인스턴스를 할당합니다. 
2. 하나의 1g.5gb instance에서 행렬곱 kernel을 실행하고 시간을 측정합니다. 행렬의 크기는 instance에 할당된 global memory를 꽉 채우도록 조절합니다. 
3. 여섯 개의 1g.5gb instance 각각에서 행렬곱을 계속 반복하는 kernel을 실행합니다. 행렬의 크기는 2번 단계와 마찬가지로 조절합니다. 
4. 나머지 하나의 1g.5gb instance에서 2번 단계와 마찬가지로 행렬곱 kernel을 실행하고 시간을 측정합니다. 
5. 2번 단계와 4번 단계에서 측정한 시간을 비교합니다. 

## 실험 결과
2번 단계와 4번 단계에서 측정한 시간은 각각 39993 ms와 39921 ms입니다.  
뚜렷한 차이는 확인되지 않습니다.  
  
아래는 2번, 4번 단계에서 사용한 kernel을 Nsight Compute로 분석한 결과입니다.  
![](https://github.com/HongBeenKim/gpu-analysis/blob/main/image/mem_profile.png)