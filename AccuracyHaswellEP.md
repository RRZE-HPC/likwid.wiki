# Accuracy Tests for Intel Xeon Haswell EN/EP/EX processor

## Hardware description
Sockets: 2<br>
Cores per socket: 14<br>
Threads per core: 2<br>
Total number of processing units: 56<br>

## Available groups
Each architecture defines a different set of performance groups. These groups help users to measure their derived metrics. Besides the event and counter defintion, a performance groups contains derived metrics that are calculated based on the measured data.<br>Here all the groups available for the Intel Xeon Haswell EN/EP/EX processor are listed:<br>

| Name | Description |
| ---- | ----------- |
| ICACHE | Instruction cache miss rate/ratio |
| BRANCH | Branch prediction miss rate/ratio |
| SBOX | Ring Transfer bandwidth |
| CLOCK | Power and Energy consumption |
| MEM | Main memory bandwidth in MBytes/s |
| TLB_DATA | L1 Data TLB miss rate/ratio |
| ENERGY | Power and Energy consumption |
| L3CACHE | L3 cache miss rate/ratio |
| QPI | QPI Link Layer data |
| L2 | L2 cache bandwidth in MBytes/s |
| L3 | L3 cache bandwidth in MBytes/s |
| CBOX | CBOX related data and metrics |
| L2CACHE | L2 cache miss rate/ratio |
| TLB_INSTR | L1 Instruction TLB miss rate/ratio |
| DATA | Load to store ratio |
| NUMA | Local and remote memory accesses |

## Available verification tests
Not all groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.<br>

| Group | Tests |
|-------|-------|
| MEM | load, store, copy, stream, triad |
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

![haswellEP_MEM_load](../images/accuracy/haswellEP/MEM_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 37272 | 6 | 103248 | 11 | 70253 | 7 |
| 128kB | 16662 | 6 | 37328 | 7 | 26990 | 6 |
| 2MB | 0 | 6 | 0 | 6 | 0 | 6 |
| 1GB | 0 | 11123 | 0 | 11355 | 0 | 11216 |


#### Verification of Group MEM with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![haswellEP_MEM_store](../images/accuracy/haswellEP/MEM_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 37272 | 6 | 103248 | 9 | 70253 | 7 |
| 128kB | 16662 | 6 | 37328 | 7 | 26990 | 6 |
| 2MB | 0 | 6 | 0 | 16684 | 0 | 1674 |
| 1GB | 0 | 16703 | 0 | 17086 | 0 | 16824 |


#### Verification of Group MEM with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![haswellEP_MEM_copy](../images/accuracy/haswellEP/MEM_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 37272 | 6 | 103248 | 6 | 70253 | 6 |
| 128kB | 16662 | 6 | 37328 | 10 | 26990 | 7 |
| 2MB | 0 | 6 | 0 | 17193 | 0 | 1725 |
| 1GB | 0 | 17048 | 0 | 17522 | 0 | 17229 |


#### Verification of Group MEM with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![haswellEP_MEM_stream](../images/accuracy/haswellEP/MEM_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 37272 | 6 | 103248 | 6 | 70253 | 6 |
| 128kB | 16662 | 6 | 37328 | 7 | 26990 | 6 |
| 2MB | 0 | 6 | 0 | 16820 | 0 | 1688 |
| 1GB | 0 | 16810 | 0 | 17183 | 0 | 16967 |


#### Verification of Group MEM with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 24kB | 20000 |
| 128kB | 10000 |
| 2MB | 7500 |
| 1GB | 50 |

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>

![haswellEP_MEM_triad](../images/accuracy/haswellEP/MEM_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 37272 | 6 | 103248 | 9 | 70253 | 7 |
| 128kB | 16662 | 6 | 37328 | 6 | 26990 | 6 |
| 2MB | 0 | 6 | 0 | 7 | 0 | 6 |
| 1GB | 0 | 16780 | 0 | 17051 | 0 | 16904 |


### Verification of Group L2
#### Verification of Group L2 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L2_load](../images/accuracy/haswellEP/L2_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 30121 | 37332 | 31331 | 37306 | 30990 |
| 4MB | 37236 | 31484 | 37328 | 31509 | 37276 | 31497 |
| 1GB | 16662 | 11008 | 16776 | 11342 | 16704 | 11162 |


#### Verification of Group L2 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L2_store](../images/accuracy/haswellEP/L2_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 36343 | 103200 | 7268 |
| 1MB | 37272 | 35880 | 37332 | 39629 | 37306 | 37763 |
| 4MB | 37236 | 16606 | 37328 | 39603 | 37276 | 33595 |
| 1GB | 16662 | 16841 | 16776 | 16968 | 16704 | 16891 |


#### Verification of Group L2 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L2_copy](../images/accuracy/haswellEP/L2_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 36759 | 37332 | 37802 | 37306 | 37584 |
| 4MB | 37236 | 36788 | 37328 | 38293 | 37276 | 37758 |
| 1GB | 16662 | 16796 | 16776 | 17408 | 16704 | 17129 |


#### Verification of Group L2 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L2_stream](../images/accuracy/haswellEP/L2_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 36730 | 37332 | 37816 | 37306 | 37373 |
| 4MB | 37236 | 36732 | 37328 | 37980 | 37276 | 37642 |
| 1GB | 16662 | 16817 | 16776 | 17055 | 16704 | 16902 |


#### Verification of Group L2 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L2_triad](../images/accuracy/haswellEP/L2_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 37125 | 37332 | 37466 | 37306 | 37307 |
| 4MB | 37236 | 16806 | 37328 | 37502 | 37276 | 33264 |
| 1GB | 16662 | 16786 | 16776 | 16921 | 16704 | 16826 |


### Verification of Group L3
#### Verification of Group L3 with Test load

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 7500 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L3_load](../images/accuracy/haswellEP/L3_load.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 30102 | 37332 | 31368 | 37306 | 30908 |
| 4MB | 37236 | 29769 | 37328 | 31475 | 37276 | 31031 |
| 1GB | 16662 | 11010 | 16776 | 11379 | 16704 | 11156 |


#### Verification of Group L3 with Test store

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L3_store](../images/accuracy/haswellEP/L3_store.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 30205 | 37332 | 32832 | 37306 | 31165 |
| 4MB | 37236 | 15609 | 37328 | 34986 | 37276 | 28081 |
| 1GB | 16662 | 15394 | 16776 | 15600 | 16704 | 15517 |


#### Verification of Group L3 with Test copy

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L3_copy](../images/accuracy/haswellEP/L3_copy.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 33809 | 37332 | 34848 | 37306 | 34585 |
| 4MB | 37236 | 33795 | 37328 | 34980 | 37276 | 34447 |
| 1GB | 16662 | 16088 | 16776 | 16477 | 16704 | 16288 |


#### Verification of Group L3 with Test stream

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L3_stream](../images/accuracy/haswellEP/L3_stream.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 33744 | 37332 | 35230 | 37306 | 34417 |
| 4MB | 37236 | 34307 | 37328 | 35399 | 37276 | 34946 |
| 1GB | 16662 | 16331 | 16776 | 16534 | 16704 | 16400 |


#### Verification of Group L3 with Test triad

| *Stream size* | *Iterations* |
|---------------|--------------|
| 12kB | 20000 |
| 1MB | 10000 |
| 4MB | 2000 |
| 1GB | 50 |

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>

![haswellEP_L3_triad](../images/accuracy/haswellEP/L3_triad.jpg)

| Variant | Plain (Min) | LIKWID (Min) | Plain (Max) | LIKWID (Max) | Plain (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 34672 | 37332 | 35130 | 37306 | 34940 |
| 4MB | 37236 | 33394 | 37328 | 34962 | 37276 | 34556 |
| 1GB | 16662 | 16268 | 16776 | 16575 | 16704 | 16406 |


