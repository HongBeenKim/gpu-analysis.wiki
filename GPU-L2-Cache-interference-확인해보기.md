# 2021.12.24.
GPU의 global memory는 access latency가 길기 때문에 데이터 접근 시 캐싱이 이루어집니다.  
캐시 사이즈가 유한하기 때문에, 다른 kernel과 캐시를 나눠 쓰게 되면 수행 시간이 증가할 것으로 예상됩니다.  
실제로 그런 영향이 있는지 확인해보기 위해서 간단한 실험을 해봤습니다. 

## 실험 설계 
전체 코드는 mm_normal.cu 파일과 auto_execute.py 파일에 있습니다. 
1. 행렬 곱 kernel을 한 개만 실행하고 수행 시간을 측정합니다. 
    ```cpp
    // record matmul - single kernel 
    cudaEventRecord(start, stream1);
    d_mm_normal<<<dimGrid, dimBlock, 0, stream1>>>(d_A1, d_B1, d_C1, N);
    cudaEventRecord(stop, stream1);
    cudaEventSynchronize(stop);
    // calculate elapsed time
    cudaEventElapsedTime(&elap_time_alone, start, stop);
    ```
2. 동일한 조건의 행렬 곱 kernel 두 개를 동시에 실행하고 둘 중 하나의 수행 시간을 측정합니다. 
    ```cpp
    // Disturbing kernel 
    d_mm_normal<<<dimGrid, dimBlock, 0, stream2>>>(d_A2, d_B2, d_C2, N);
    // Disturbed kernel 
    cudaEventRecord(start, stream1);
    d_mm_normal<<<dimGrid, dimBlock, 0, stream1>>>(d_A3, d_B3, d_C3, N);
    cudaEventRecord(stop, stream1);
    cudaEventSynchronize(stop);
    // calculate elapsed time
    cudaEventElapsedTime(&elap_time_disturb, start, stop);
    ```
3. 행렬의 크기를 바꿔가면서 두 수행 시간의 비율 (elap_time_disturb/elap_time_alone)을 측정합니다. 

## 실험 결과
![수행 시간 비율 - 행렬 크기 그래프](https://github.com/HongBeenKim/gpu-analysis/blob/main/image/cache_result_2.png)

## 해석
행렬 크기가 약 1.5 MB일 때까지는 수행 시간 비율이 1에 가깝다가 그 이후로는 점차 증가하는 모습을 보입니다.  
실험에 사용된 RTX 3090의 L2 cache 크기가 6 MB이고, 한 kernel당 같은 크기의 matrix 세 개에 접근하기 때문인 것으로 보입니다.  
행렬 크기가 제곱수일 때에는 비율이 갑자기 급감하는 양상을 보이는데, 이에 대한 이유는 아직 생각 중입니다. 

# 2022.01.03.
이전 실험에서는 하나의 프로세스에서 두 개의 kernel을 실행했다면,  
이번에는 Nvidia MPS (Multi-Process Service) daemon을 띄워 놓고 하나의 kernel을 실행하는 프로세스 두 개를 동시에 실행했습니다. 

## 실험 결과
![수행 시간 비율 - 행렬 크기 그래프](https://github.com/HongBeenKim/gpu-analysis/blob/main/image/mps_result.png)   

## 해석
전체적인 패턴은 이전 실험과 비슷하게 나타납니다.  
추가로 Computing Time Ratio가 급감하는 지점들에서는 그렇지 않은 지점들과 다르게  
행렬의 각 axis에 대한 dimension이 8의 배수인 것을 확인했습니다.  

# 2022.01.07.
A100 GPU + MIG 환경으로 넘어왔습니다.  
한 개의 1g.5gb 인스턴스에서 kernel 두 개를 실행해본 뒤에,  
두 개의 1g.5gb 인스턴스에서 각각 한 개의 kernel을 실행해봤습니다.  
1g.5gb 인스턴스의 L2 cache size는 5 MB 입니다. 

## 실험 결과
아래 Data 링크의 MIG single inst. 시트와 MIG separate inst. 시트에서 확인할 수 있습니다.  

## 해석
한 개의 인스턴스에서 두 kernel을 실행한 경우 computing time ratio가 증가하는 구간이 확인되지만,  
두 개의 인스턴스에서 각각 실행한 경우는 뚜렷하게 확인되지 않습니다.  
인스턴스별로 cache가 격리되어있기 때문인 것으로 생각됩니다. 

## 의문점
두 개의 인스턴스를 사용한 경우 행렬 크기가 2000 KB를 넘어가는 순간부터  
computing time ratio에 fluctuation이 발생하는 이유가 무엇인지?

# 2022.01.14.
지금까지 해 본 실험들 모두를 A100 GPU에서 다시 해봤습니다.  
아래 표와 같은 조건으로 kernel 실행 시간을 측정했습니다.  
|Measurement|Description|
|--------|---|
|baseline|1 instance, 1 process, 1 kernel|
|stream|1 instance, 1 process, 2 kernel|
|process|1 instance, 2 process, 각 process 마다 1 kernel|
|instance|2 instance, 각 instance마다 1 process, 각 process 마다 1 kernel|

>instance profile은 모두 1g.5gb 입니다.  
>모든 조건에서 MPS daemon이 실행 중이었습니다.  
>10회씩 측정한 후 그 평균을 사용했습니다. 

## 실험 결과
아래 Data 링크의 A100_All 시트에서 확인할 수 있습니다.  

# Data
https://docs.google.com/spreadsheets/d/1Vi0IHPs4CpMr6sqhDMueUU6zeW5I95QXXCPHAedYt5I/edit?usp=sharing