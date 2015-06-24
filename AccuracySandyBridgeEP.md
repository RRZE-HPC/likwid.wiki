# Accuracy Tests for Intel Xeon SandyBridge EN/EP processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU E5-2687W 0 @ 3.10GHz<br>
CPU stepping: 7<br>
Sockets: 2<br>
Cores per socket: 8<br>
Threads per core: 2<br>
Total number of processing units: 32<br>

## Available groups
Each architecture defines a different set of performance groups. These groups help users to measure their derived metrics. Besides the event and counter defintion, a performance groups contains derived metrics that are calculated based on the measured data.<br>Here all the groups available for the Intel Xeon SandyBridge EN/EP processor are listed:<br>

| Name | Description |
| ---- | ----------- |
| TLB_INSTR | L1 Instruction TLB miss rate/ratio |
| TLB_DATA | L1 Data TLB miss rate/ratio |
| ICACHE | Instruction cache miss rate/ratio |
| FLOPS_AVX | Packed AVX MFlops/s |
| CLOCK | Power and Energy consumption |
| MEM | Main memory bandwidth in MBytes/s |
| MEM_DP | Overview of arithmetic and main memory performance |
| ENERGY | Power and Energy consumption |
| FLOPS_SP | Single Precision MFlops/s |
| MEM_SP | Overview of arithmetic and main memory performance |
| NUMA | Local and remote memory accesses |
| L3CACHE | L3 cache miss rate/ratio |
| QPI | QPI traffic between sockets |
| L2 | L2 cache bandwidth in MBytes/s |
| L3 | L3 cache bandwidth in MBytes/s |
| BRANCH | Branch prediction miss rate/ratio |
| L2CACHE | L2 cache miss rate/ratio |
| FLOPS_DP | Double Precision MFlops/s |
| DATA | Load to store ratio |
| CACHES | Some data from the CBOXes |

## Available verification tests
Not all groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.<br>

| Group | Tests |
|-------|-------|
| MEM | load, store, copy, stream, triad |
| FLOPS_SP | sum |
| L2 | load, store, copy, stream, triad |
| L3 | load, store, copy, stream, triad |

## Accuracy comparison
For each varification group, the tests are performed twice. Once in a plain manner without measuring but calculating the resulting values and once through an instumented code with LIKWID.<br>

### Verification of Group MEM
#### Verification of Group MEM with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_MEM_load](../images/accuracy/sandybridgeEP/MEM_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 13 | 6997 | 15 | 6988 | 14 |
| 128kB | 7263 | 13 | 7272 | 15 | 7267 | 14 |
| 2MB | 3584 | 13 | 3678 | 14 | 3641 | 14 |
| 1GB | 2208 | 14721 | 2211 | 14774 | 2210 | 14746 |


#### Verification of Group MEM with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_MEM_store](../images/accuracy/sandybridgeEP/MEM_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 13 | 6997 | 14 | 6988 | 14 |
| 128kB | 7263 | 13 | 7272 | 14 | 7267 | 14 |
| 2MB | 3584 | 13 | 3678 | 15 | 3641 | 14 |
| 1GB | 2208 | 22582 | 2211 | 22643 | 2210 | 22601 |


#### Verification of Group MEM with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_MEM_copy](../images/accuracy/sandybridgeEP/MEM_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 13 | 6997 | 18 | 6988 | 15 |
| 128kB | 7263 | 13 | 7272 | 14 | 7267 | 14 |
| 2MB | 3584 | 13 | 3678 | 14 | 3641 | 14 |
| 1GB | 2208 | 21111 | 2211 | 22002 | 2210 | 21863 |


#### Verification of Group MEM with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_MEM_stream](../images/accuracy/sandybridgeEP/MEM_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 13 | 6997 | 18 | 6988 | 14 |
| 128kB | 7263 | 13 | 7272 | 14 | 7267 | 14 |
| 2MB | 3584 | 13 | 3678 | 16 | 3641 | 14 |
| 1GB | 2208 | 20473 | 2211 | 20523 | 2210 | 20502 |


#### Verification of Group MEM with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_MEM_triad](../images/accuracy/sandybridgeEP/MEM_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 13 | 6997 | 14 | 6988 | 14 |
| 128kB | 7263 | 13 | 7272 | 15 | 7267 | 14 |
| 2MB | 3584 | 13 | 3678 | 16 | 3641 | 14 |
| 1GB | 2208 | 20160 | 2211 | 20271 | 2210 | 20235 |


### Verification of Group FLOPS_SP
#### Verification of Group FLOPS_SP with Test sum

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 5000 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![sandybridgeEP_FLOPS_SP_sum](../images/accuracy/sandybridgeEP/FLOPS_SP_sum.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6978 | 14895 | 6997 | 14930 | 6988 | 14920 |
| 128kB | 7263 | 12261 | 7272 | 12312 | 7267 | 12284 |
| 2MB | 3584 | 8898 | 3678 | 8917 | 3641 | 8904 |
| 1GB | 2208 | 3707 | 2211 | 3720 | 2210 | 3713 |


### Verification of Group L2
#### Verification of Group L2 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L2_load](../images/accuracy/sandybridgeEP/L2_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 32759 | 6990 | 32825 | 6985 | 32804 |
| 4MB | 7263 | 32763 | 7272 | 33000 | 7267 | 32869 |
| 1GB | 7264 | 14689 | 7270 | 14735 | 7267 | 14716 |


#### Verification of Group L2 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L2_store](../images/accuracy/sandybridgeEP/L2_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 51925 | 6990 | 52005 | 6985 | 51966 |
| 4MB | 7263 | 51997 | 7272 | 52022 | 7267 | 52010 |
| 1GB | 7264 | 22552 | 7270 | 22624 | 7267 | 22582 |


#### Verification of Group L2 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L2_copy](../images/accuracy/sandybridgeEP/L2_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 48774 | 6990 | 48862 | 6985 | 48807 |
| 4MB | 7263 | 48571 | 7272 | 48620 | 7267 | 48604 |
| 1GB | 7264 | 21147 | 7270 | 21983 | 7267 | 21640 |


#### Verification of Group L2 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L2_stream](../images/accuracy/sandybridgeEP/L2_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 46526 | 6990 | 46626 | 6985 | 46581 |
| 4MB | 7263 | 46247 | 7272 | 46306 | 7267 | 46285 |
| 1GB | 7264 | 20452 | 7270 | 20515 | 7267 | 20480 |


#### Verification of Group L2 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L2_triad](../images/accuracy/sandybridgeEP/L2_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 44261 | 6990 | 44395 | 6985 | 44339 |
| 4MB | 7263 | 43903 | 7272 | 43995 | 7267 | 43956 |
| 1GB | 7264 | 20225 | 7270 | 20295 | 7267 | 20252 |


### Verification of Group L3
#### Verification of Group L3 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L3_load](../images/accuracy/sandybridgeEP/L3_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 26759 | 6990 | 26785 | 6985 | 26771 |
| 4MB | 7263 | 26760 | 7272 | 26809 | 7267 | 26791 |
| 1GB | 7264 | 12503 | 7270 | 12541 | 7267 | 12519 |


#### Verification of Group L3 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L3_store](../images/accuracy/sandybridgeEP/L3_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 40939 | 6990 | 41040 | 6985 | 40993 |
| 4MB | 7263 | 40602 | 7272 | 40693 | 7267 | 40659 |
| 1GB | 7264 | 19441 | 7270 | 19538 | 7267 | 19500 |


#### Verification of Group L3 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L3_copy](../images/accuracy/sandybridgeEP/L3_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 42705 | 6990 | 42772 | 6985 | 42739 |
| 4MB | 7263 | 42526 | 7272 | 42577 | 7267 | 42560 |
| 1GB | 7264 | 19129 | 7270 | 19857 | 7267 | 19676 |


#### Verification of Group L3 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L3_stream](../images/accuracy/sandybridgeEP/L3_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 42276 | 6990 | 42350 | 6985 | 42303 |
| 4MB | 7263 | 41837 | 7272 | 41969 | 7267 | 41923 |
| 1GB | 7264 | 18945 | 7270 | 19000 | 7267 | 18972 |


#### Verification of Group L3 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![sandybridgeEP_L3_triad](../images/accuracy/sandybridgeEP/L3_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6985 | 0 | 6997 | 0 | 6990 | 0 |
| 1MB | 6978 | 39887 | 6990 | 39975 | 6985 | 39945 |
| 4MB | 7263 | 39426 | 7272 | 39478 | 7267 | 39448 |
| 1GB | 7264 | 19002 | 7270 | 19087 | 7267 | 19056 |

