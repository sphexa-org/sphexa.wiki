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

## Cray's perftools

### > Compute node(s) energy usage

Setup the environment with perftools loaded, for example:

```
module swap PrgEnv-cray PrgEnv-gnu
module load perftools
cmake --build ...
# -> myexe
```

Instrument the executable with `pat_build` tracing flag:

```
pat_build -f -g mpi build/myexe
# -> myexe+pat
```

Run the job (--cpu_bind is mandatory):

```
srun --cpu_bind=rank -n8 --ntasks-per-node=1 ./myexe+pat
```

Report the power usage for each compute node with `pat_report`:

```
pat_report -O program_energy -s pe=ALL myexe+pat+35827-8637756t > rpt.txt
```

A typical output will be:

```
  This table shows energy and power usage for the nodes with the
    maximum, mean, and minimum usage, as well as the sum of usage over
    all nodes.
    Energy and power for accelerators is also shown, if applicable.
  For further explanation, see the "General table notes" below, or
    use:  pat_report -v -O program_energy ...

Table 1:  Program energy and power usage (from Cray PM)

   Node |      Node |  Process | Node Id
 Energy | Power (W) |     Time |  PE
    (J) |           |          |
   9,203 | 3,589.734 | 2.563700 | Total
|---------------------------------------------
|  1,440 |   561.585 | 2.564172 | nid.7
|        |           |          |  pe.7
|  1,292 |   504.010 | 2.563443 | nid.4
|        |           |          |  pe.4
|     -- |        -- | 2.563432 | nid.6
|        |           |          |  pe.6
```

- Tested on Lumi, Piz Daint and Alps.
