## App 단위 스케줄링 vs Kernel 단위 스케줄링
App의 kernel launch api를 hooking해서 kernel별로 instance를 할당할 것인지,  
아니면 app별로 instance를 할당할 것인지 고민해봤습니다.  
Kernel별로 할당하는 편이 좀 더 섬세한 스케줄링이 가능하지 않겠나 생각이 듭니다. 

## Dynamic Profiling vs Static Profiling
아래 두 가지 가정 하에 dynamic profiling이 낫겠다는 생각이 듭니다.  
> 1. Kernel 단위 스케줄링 
> 2. CUDA application들은 대체로 kernel을 여러 번 반복 실행함

Dynamic profiling이 상대적으로 정확하지만, overhead가 크다고 알려져 있습니다.  
그러나 2번 가정이 충족된다면 kernel이 최초 실행될 때 한 번만 profiling해서 스케줄러에 캐싱해놓으면 됩니다.  

## 뒤늦게 발견한 CUDA api의 한계점 
의외로, kernel을 어떤 MIG instance에서 launch할지 선택할 수가 없다고 합니다.  
`cudaSetDevice()` api가 있길래 당연히 이걸로 될 줄 알았는데 아직 MIG instance는 지원을 안 한다고 하네요..  
추후 api 업데이트에서 지원할 가능성은 있다고 합니다.  
(https://forums.developer.nvidia.com/t/how-to-use-cudasetdevice-to-select-devices-while-using-mig-on-a100/190283?u=user108088)

그래서 일단은 앞서 언급한 두 고민이 의미가 없어진 것 같습니다.  
선택의 여지 없이 app 단위 스케줄링으로 결정해야겠네요.  
그러면 dynamic profiling을 적용하기도 어려워 보입니다.