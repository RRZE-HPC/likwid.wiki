# Accuracy Tests for Intel Xeon IvyBridge EN/EP/EX processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz<br>
CPU stepping: 4<br>
Sockets: 2<br>
Cores per socket: 10<br>
Threads per core: 2<br>
Total number of processing units: 40<br>

## Available groups
Each architecture defines a different set of performance groups. These groups help users to measure their derived metrics. Besides the event and counter defintion, a performance groups contains derived metrics that are calculated based on the measured data.<br>Here all the groups available for the Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz are listed:<br>

| Name | Description |
| ---- | ----------- |
| ICACHE | Instruction cache miss rate/ratio |
| CLOCK | Power and Energy consumption |
| FLOPS_SP | Single Precision MFlops/s |
| CBOX | CBOX related data and metrics |
| L2CACHE | L2 cache miss rate/ratio |
| DATA | Load to store ratio |
| QPI | QPI Link Layer data |
| FLOPS_AVX | Packed AVX MFlops/s |
| TLB_DATA | L1 Data TLB miss rate/ratio |
| L3CACHE | L3 cache miss rate/ratio |
| FLOPS_DP | Double Precision MFlops/s |
| ENERGY | Power and Energy consumption |
| MEM_DP | Power and Energy consumption |
| MEM_SP | Power and Energy consumption |
| TLB_INSTR | L1 Instruction TLB miss rate/ratio |
| NUMA | Local and remote memory accesses |
| UNCORECLOCK | All Clocks |
| MEM | Main memory bandwidth in MBytes/s |
| BRANCH | Branch prediction miss rate/ratio |
| L2 | L2 cache bandwidth in MBytes/s |
| CACHES | Cache bandwidth in MBytes/s |
| L3 | L3 cache bandwidth in MBytes/s |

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

![ivybridgeEP_MEM_load](../images/accuracy/ivybridgeEP/MEM_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 15 | 6675 | 17 | 6635 | 15 |
| 128kB | 6471 | 15 | 6685 | 16 | 6634 | 15 |
| 2MB | 3359 | 15 | 3480 | 17 | 3441 | 16 |
| 1GB | 2053 | 18151 | 2112 | 18203 | 2097 | 18176 |


#### Verification of Group MEM with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![ivybridgeEP_MEM_store](../images/accuracy/ivybridgeEP/MEM_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 15 | 6675 | 17 | 6635 | 16 |
| 128kB | 6471 | 15 | 6685 | 16 | 6634 | 15 |
| 2MB | 3359 | 15 | 3480 | 17 | 3441 | 16 |
| 1GB | 2053 | 19941 | 2112 | 19976 | 2097 | 19961 |


#### Verification of Group MEM with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![ivybridgeEP_MEM_copy](../images/accuracy/ivybridgeEP/MEM_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 15 | 6675 | 18 | 6635 | 16 |
| 128kB | 6471 | 15 | 6685 | 17 | 6634 | 15 |
| 2MB | 3359 | 15 | 3480 | 17 | 3441 | 16 |
| 1GB | 2053 | 20128 | 2112 | 20396 | 2097 | 20346 |


#### Verification of Group MEM with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![ivybridgeEP_MEM_stream](../images/accuracy/ivybridgeEP/MEM_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 15 | 6675 | 20 | 6635 | 16 |
| 128kB | 6471 | 15 | 6685 | 16 | 6634 | 15 |
| 2MB | 3359 | 15 | 3480 | 17 | 3441 | 16 |
| 1GB | 2053 | 18405 | 2112 | 18485 | 2097 | 18450 |


#### Verification of Group MEM with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![ivybridgeEP_MEM_triad](../images/accuracy/ivybridgeEP/MEM_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 15 | 6675 | 17 | 6635 | 15 |
| 128kB | 6471 | 15 | 6685 | 17 | 6634 | 16 |
| 2MB | 3359 | 15 | 3480 | 21 | 3441 | 16 |
| 1GB | 2053 | 17173 | 2112 | 17224 | 2097 | 17198 |


### Verification of Group FLOPS_SP
#### Verification of Group FLOPS_SP with Test sum

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 5000 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![ivybridgeEP_FLOPS_SP_sum](../images/accuracy/ivybridgeEP/FLOPS_SP_sum.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6486 | 13709 | 6675 | 14155 | 6635 | 14101 |
| 128kB | 6471 | 10853 | 6685 | 11611 | 6634 | 11452 |
| 2MB | 3359 | 8699 | 3480 | 8776 | 3441 | 8759 |
| 1GB | 2053 | 4603 | 2112 | 4611 | 2097 | 4607 |


### Verification of Group L2
#### Verification of Group L2 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L2_load](../images/accuracy/ivybridgeEP/L2_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 32745 | 6675 | 32786 | 6597 | 32760 |
| 4MB | 6621 | 32563 | 6685 | 32962 | 6653 | 32814 |
| 1GB | 6471 | 18143 | 6659 | 18164 | 6615 | 18153 |


#### Verification of Group L2 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L2_store](../images/accuracy/ivybridgeEP/L2_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 49433 | 6675 | 49479 | 6673 | 49455 |
| 1MB | 6486 | 49196 | 6675 | 49255 | 6597 | 49226 |
| 4MB | 6621 | 19928 | 6685 | 19948 | 6653 | 19937 |
| 1GB | 6471 | 0 | 6659 | 0 | 6615 | 0 |


#### Verification of Group L2 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L2_copy](../images/accuracy/ivybridgeEP/L2_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 5 | 6673 | 1 |
| 1MB | 6486 | 46464 | 6675 | 46493 | 6597 | 46479 |
| 4MB | 6621 | 44230 | 6685 | 46276 | 6653 | 45594 |
| 1GB | 6471 | 19867 | 6659 | 20406 | 6615 | 20286 |


#### Verification of Group L2 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L2_stream](../images/accuracy/ivybridgeEP/L2_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 44268 | 6675 | 44326 | 6597 | 44297 |
| 4MB | 6621 | 43602 | 6685 | 44059 | 6653 | 43951 |
| 1GB | 6471 | 18367 | 6659 | 18450 | 6615 | 18398 |


#### Verification of Group L2 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L2_triad](../images/accuracy/ivybridgeEP/L2_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 42340 | 6675 | 42432 | 6597 | 42387 |
| 4MB | 6621 | 42058 | 6685 | 42140 | 6653 | 42107 |
| 1GB | 6471 | 17152 | 6659 | 17206 | 6615 | 17190 |


### Verification of Group L3
#### Verification of Group L3 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L3_load](../images/accuracy/ivybridgeEP/L3_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 26996 | 6675 | 27263 | 6597 | 27200 |
| 4MB | 6621 | 27553 | 6685 | 27602 | 6653 | 27584 |
| 1GB | 6471 | 16404 | 6659 | 16432 | 6615 | 16419 |


#### Verification of Group L3 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L3_store](../images/accuracy/ivybridgeEP/L3_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 38945 | 6675 | 38971 | 6673 | 38958 |
| 1MB | 6486 | 37653 | 6675 | 38718 | 6597 | 38486 |
| 4MB | 6621 | 17859 | 6685 | 17893 | 6653 | 17877 |
| 1GB | 6471 | 0 | 6659 | 0 | 6615 | 0 |


#### Verification of Group L3 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L3_copy](../images/accuracy/ivybridgeEP/L3_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 40950 | 6675 | 40991 | 6597 | 40972 |
| 4MB | 6621 | 39584 | 6685 | 40718 | 6653 | 40387 |
| 1GB | 6471 | 18650 | 6659 | 19041 | 6615 | 18944 |


#### Verification of Group L3 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L3_stream](../images/accuracy/ivybridgeEP/L3_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 40323 | 6675 | 40517 | 6597 | 40431 |
| 4MB | 6621 | 40129 | 6685 | 40208 | 6653 | 40174 |
| 1GB | 6471 | 17858 | 6659 | 17888 | 6615 | 17875 |


#### Verification of Group L3 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![ivybridgeEP_L3_triad](../images/accuracy/ivybridgeEP/L3_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 6671 | 0 | 6675 | 0 | 6673 | 0 |
| 1MB | 6486 | 38494 | 6675 | 38565 | 6597 | 38528 |
| 4MB | 6621 | 38162 | 6685 | 38231 | 6653 | 38202 |
| 1GB | 6471 | 16833 | 6659 | 16884 | 6615 | 16864 |
