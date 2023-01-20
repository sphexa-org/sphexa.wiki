# Measuring Power Usage

## pmt.git

### > GPUs

Get power usage with:

```
srun pmt/bin/NVML-test ./my-cuda-exe
srun pmt/bin/ROCM-test ./my-hip-exe
```

A typical job output will be (gpu usage only):

```
Runtime: 0.851007 s
Joules: 37.369 J
Watt: 43.9115 W
```

> export `PMT_DUMPFILE=mydata` to save the collected data to a file.

#### API
- NVIDIA/cuda: nvml/NVML.cpp calls [nvmlDeviceGetPowerUsage](https://docs.nvidia.com/deploy/nvml-api/group__nvmlDeviceQueries.html)
- AMD/rocm: rocm/ROCM.cpp calls [rsmi_dev_power_ave_get](https://docs.amd.com/bundle/SMI-API-Guide-v5.2/page/group__PowerQuer.html)

#### WIP

> code instrumentation (function level)