`nvidia_p2p_get_pages()` 함수가 내부적으로 호출하는 함수를 추적하다 보면 `RmThirdPartyP2PGetPages()` 함수를 찾을 수 있습니다.  
해당 함수에는 아래와 같이 page table을 채우는 코드가 포함되어 있습니다. 
```c
// fill page table entries
fbApertureOffset = pExtentInfo->fbApertureOffset + mappingOffset;
lastAddress = (address + mappingLength - 1);

while (address < lastAddress)
{
    if (ppWreqMbH != NULL && ppRreqMbH != NULL)
    {
        (*ppWreqMbH)[entries] = 0;
        (*ppRreqMbH)[entries] = 0;
    }

    physicalFbAddress = gpumgrGetGpuPhysFbAddr(pGpu);

    nv_printf(NV_DBG_ERRORS, "bar_mapping %u 0x%llx %lu\n", pid, physicalFbAddress, fbApertureOffset);

    (*ppPhysicalAddresses)[entries] = (physicalFbAddress +
                                       fbApertureOffset);
    fbApertureOffset += NVRM_P2P_PAGESIZE_BIG_64K;
    address += NVRM_P2P_PAGESIZE_BIG_64K;
    offset += NVRM_P2P_PAGESIZE_BIG_64K;
    entries++;
}
```
Page table의 각 entry에 `physicalFbAddress + fbApertureOffset` 를 쓰는데,  
우선 `physicalFbAddress` 는 GPU BAR1에 적힌 BAR1 space의 시작 주소임을 확인했습니다.  
```console
dtb05045@a1:~/open-gpu-kernel-modules$ lspci -s 4b:00.0 -v
4b:00.0 3D controller: NVIDIA Corporation GA100 [A100 PCIe 40GB] (rev a1)
        Subsystem: NVIDIA Corporation Device 145f
        Physical Slot: 2
        Flags: bus master, fast devsel, latency 0, IRQ 18, NUMA node 0
        Memory at ba000000 (32-bit, non-prefetchable) [size=16M]
        Memory at 20d000000000 (64-bit, prefetchable) [size=64G]        // Same with physicalFbAddress 
        Memory at 20f020000000 (64-bit, prefetchable) [size=32M]
        Capabilities: <access denied>
        Kernel driver in use: nvidia
        Kernel modules: nvidiafb, nouveau, nvidia_drm, nvidia
```
결국 `fbApertureOffset` 을 통해 GPU instance간 BAR1 space 분할을 구현하는 것 같습니다.  
일곱 개의 1g.5gb instance를 할당하고 각각에서 `nvidia_p2p_get_pages()` 를 호출하면 `fbApertureOffset` 이 아래 표와 같이 잡힙니다.  
즉, 총 64 GB의 BAR1 space를 각 instance가 8 GB씩 나눠서 사용하는 것으로 보입니다. 
|GPU instance 구분 (i)|fbApertureOffset (offset(i))|offset(i + 1) - offset(i)|
|-----|-----|-----|
|0|4194304|8 GB|
|1|8594128896|8 GB|
|2|17184063488|16 GB|
|3|34363932672|8 GB - 2 MB|
|4|42951770112|8 GB|
|5|51541704704|8 GB|
|6|60131639296|8 GB - 2MB|