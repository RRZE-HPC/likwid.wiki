# Accuracy Tests for Intel Core Haswell processor

## Hardware description
CPU name: Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz<br>
CPU stepping: 3<br>
Sockets: 1<br>
Cores per socket: 4<br>
Threads per core: 2<br>
Total number of processing units: 8<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| BRANCH | load, triad, copy, stream, store |
| DATA | triad, copy, stream, store |
| FLOPS_AVX | ddot_avx, triad_avx, striad_avx, daxpy_avx |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_BRANCH_load](./images/accuracy/haswell/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% |
| 1MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 4MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 1GB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_BRANCH_triad](./images/accuracy/haswell/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.64% | 19.00 | 18.69 | -1.64% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_BRANCH_copy](./images/accuracy/haswell/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_BRANCH_stream](./images/accuracy/haswell/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% |
| 1MB | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_BRANCH_store](./images/accuracy/haswell/BRANCH_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% |
| 1MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_DATA_triad](./images/accuracy/haswell/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% |
| 4MB | 3.00 | 3.00 | -0.02% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | -0.01% |
| 1GB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | -0.01% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_DATA_copy](./images/accuracy/haswell/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% |
| 1MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 4MB | 1.00 | 1.00 | -0.02% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | -0.01% |
| 1GB | 1.00 | 1.00 | -0.03% | 1.00 | 1.00 | -0.01% | 1.00 | 1.00 | -0.01% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_DATA_stream](./images/accuracy/haswell/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% |
| 1MB | 2.00 | 2.00 | -0.06% | 2.00 | 2.00 | -0.01% | 2.00 | 2.00 | -0.03% |
| 4MB | 2.00 | 2.00 | -0.08% | 2.00 | 2.00 | -0.01% | 2.00 | 2.00 | -0.02% |
| 1GB | 2.00 | 2.00 | -0.06% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | -0.03% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswell_DATA_store](./images/accuracy/haswell/DATA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.01 | 7.09% | 0.00 | 0.01 | 7.08% | 0.00 | 0.01 | 7.08% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |


### Verification of Group FLOPS_AVX

#### Verification of Group FLOPS_AVX with Test ddot_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswell_FLOPS_AVX_ddot_avx](./images/accuracy/haswell/FLOPS_AVX_ddot_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 9688.00 | 9702.82 | 0.15% | 9718.00 | 9733.35 | 0.16% | 9714.20 | 9729.15 | 0.15% |
| 128kB | 8385.00 | 8388.47 | 0.04% | 9306.00 | 9309.96 | 9.86% | 9122.90 | 9126.60 | 0.04% |
| 2MB | 5774.00 | 5775.68 | 0.03% | 5798.00 | 5799.39 | 0.39% | 5791.30 | 5792.52 | 0.02% |
| 1GB | 2167.00 | 2168.24 | 0.06% | 2187.00 | 2187.80 | 0.86% | 2180.70 | 2181.39 | 0.03% |


#### Verification of Group FLOPS_AVX with Test triad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswell_FLOPS_AVX_triad_avx](./images/accuracy/haswell/FLOPS_AVX_triad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 11813.00 | 11816.40 | 0.03% | 12174.00 | 12176.64 | 2.94% | 12126.70 | 12129.54 | 0.02% |
| 128kB | 3577.00 | 3577.93 | 0.03% | 4428.00 | 4428.74 | 19.20% | 4313.50 | 4314.32 | 0.02% |
| 2MB | 2541.00 | 2541.79 | 0.03% | 2545.00 | 2545.61 | 0.13% | 2543.50 | 2544.20 | 0.03% |
| 1GB | 946.00 | 946.29 | 0.03% | 950.00 | 950.33 | 0.39% | 948.40 | 949.13 | 0.08% |


#### Verification of Group FLOPS_AVX with Test striad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswell_FLOPS_AVX_striad_avx](./images/accuracy/haswell/FLOPS_AVX_striad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 16894.00 | 16898.54 | 0.03% | 17196.00 | 17199.79 | 1.73% | 17093.70 | 17097.89 | 0.02% |
| 128kB | 5416.00 | 5417.50 | 0.03% | 5504.00 | 5504.69 | 1.57% | 5468.90 | 5469.98 | 0.02% |
| 2MB | 3174.00 | 3174.55 | 0.02% | 3182.00 | 3183.29 | 0.23% | 3179.40 | 3180.24 | 0.03% |
| 1GB | 1055.00 | 1055.27 | 0.03% | 1197.00 | 1197.36 | 11.84% | 1174.50 | 1175.03 | 0.04% |


#### Verification of Group FLOPS_AVX with Test daxpy_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswell_FLOPS_AVX_daxpy_avx](./images/accuracy/haswell/FLOPS_AVX_daxpy_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 16053.00 | 16055.68 | 0.02% | 17364.00 | 17368.12 | 7.53% | 17220.40 | 17223.88 | 0.02% |
| 128kB | 6661.00 | 6662.48 | 0.02% | 6732.00 | 6732.72 | 1.03% | 6715.40 | 6716.62 | 0.02% |
| 2MB | 4234.00 | 4234.52 | 0.01% | 4247.00 | 4248.29 | 0.29% | 4237.30 | 4238.44 | 0.03% |
| 1GB | 1603.00 | 1603.22 | 0.01% | 1616.00 | 1616.61 | 0.79% | 1612.60 | 1613.23 | 0.04% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswell_L2_load](./images/accuracy/haswell/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 36190.00 | 36468.41 | 0.77% | 36600.00 | 36882.37 | 0.36% | 36355.80 | 36638.06 | 0.78% |
| 129kB | 35710.00 | 35902.27 | 0.54% | 36547.00 | 36743.77 | 1.76% | 36049.20 | 36244.02 | 0.54% |
| 173kB | 35009.00 | 35148.94 | 0.40% | 35879.00 | 36021.78 | 2.03% | 35377.20 | 35521.41 | 0.41% |
| 217kB | 34996.00 | 35116.39 | 0.34% | 36426.00 | 36548.92 | 3.60% | 35611.60 | 35732.47 | 0.34% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswell_L2_triad](./images/accuracy/haswell/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 59740.00 | 61731.62 | 3.33% | 61668.75 | 63575.79 | 0.10% | 60820.75 | 62694.83 | 3.08% |
| 129kB | 59657.50 | 61171.80 | 2.54% | 61556.25 | 63236.69 | 0.62% | 60889.00 | 62511.57 | 2.66% |
| 173kB | 58700.00 | 60090.89 | 2.37% | 61701.25 | 63314.32 | 2.61% | 59726.25 | 61210.61 | 2.49% |
| 217kB | 56706.25 | 57975.39 | 2.24% | 59865.00 | 61397.74 | 3.16% | 58180.75 | 59575.15 | 2.40% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswell_L2_copy](./images/accuracy/haswell/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 67965.00 | 68309.07 | 0.51% | 71034.00 | 71410.68 | 3.84% | 69762.90 | 70125.96 | 0.52% |
| 129kB | 62683.50 | 62881.07 | 0.32% | 71782.50 | 72064.75 | 12.40% | 69768.00 | 70032.45 | 0.38% |
| 173kB | 66102.00 | 66294.11 | 0.29% | 70647.00 | 70851.85 | 6.16% | 68778.00 | 68981.11 | 0.30% |
| 217kB | 65029.50 | 65169.52 | 0.22% | 67522.50 | 67668.31 | 3.48% | 66134.10 | 66277.23 | 0.22% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswell_L2_stream](./images/accuracy/haswell/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 91433.71 | 92134.34 | 0.77% | 93733.66 | 94448.08 | 1.71% | 92255.56 | 92961.27 | 0.76% |
| 129kB | 81008.64 | 81437.26 | 0.53% | 92781.68 | 93259.02 | 12.23% | 89380.70 | 89841.43 | 0.52% |
| 173kB | 82373.94 | 82799.54 | 0.52% | 92663.02 | 93058.50 | 10.64% | 87428.75 | 87806.52 | 0.43% |
| 217kB | 81239.30 | 81517.65 | 0.34% | 86635.17 | 86932.17 | 5.91% | 83158.19 | 83440.92 | 0.34% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswell_L2_store](./images/accuracy/haswell/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 52722.00 | 52860.17 | 0.26% | 54740.00 | 54907.08 | 3.43% | 54263.20 | 54425.00 | 0.30% |
| 129kB | 52536.00 | 52642.26 | 0.20% | 54856.00 | 54983.75 | 4.04% | 54188.40 | 54308.80 | 0.22% |
| 173kB | 50780.00 | 50816.76 | 0.07% | 53254.00 | 53241.87 | 4.58% | 52226.40 | 52248.95 | 0.04% |
| 217kB | 51858.00 | 51922.58 | 0.12% | 52780.00 | 52849.69 | 1.62% | 52353.20 | 52416.86 | 0.12% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswell_L3_load](./images/accuracy/haswell/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 33095.00 | 33142.81 | 0.14% | 34456.00 | 34487.73 | 3.81% | 33877.80 | 33928.83 | 0.15% |
| 7192kB | 24768.00 | 24831.73 | 0.26% | 27983.00 | 28056.42 | 11.26% | 26904.40 | 26975.53 | 0.26% |
| 10622kB | 19093.00 | 19141.79 | 0.26% | 21045.00 | 21101.21 | 9.04% | 20633.80 | 20690.14 | 0.27% |
| 14052kB | 18613.00 | 18663.73 | 0.27% | 18887.00 | 18937.42 | 1.18% | 18754.40 | 18804.48 | 0.27% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswell_L3_triad](./images/accuracy/haswell/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 53244.02 | 49863.34 | -6.35% | 53954.51 | 50524.21 | -5.11% | 53756.69 | 50337.51 | -6.36% |
| 7192kB | 45131.38 | 42198.66 | -6.50% | 46031.16 | 43044.79 | -4.62% | 45588.87 | 42628.07 | -6.49% |
| 10622kB | 27227.86 | 25358.48 | -6.87% | 32095.97 | 29633.81 | -8.84% | 28290.53 | 26300.56 | -7.03% |
| 14052kB | 23702.07 | 21563.27 | -9.02% | 23862.03 | 21713.81 | -8.39% | 23796.18 | 21647.18 | -9.03% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswell_L3_copy](./images/accuracy/haswell/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 53173.50 | 52772.38 | -0.75% | 53514.00 | 53093.76 | -0.15% | 53398.80 | 52999.12 | -0.75% |
| 7192kB | 45081.00 | 44659.96 | -0.93% | 46123.50 | 45737.82 | -1.46% | 45555.60 | 45159.37 | -0.87% |
| 10622kB | 26830.50 | 26640.57 | -0.71% | 31738.50 | 30976.58 | -15.45% | 30512.40 | 29863.06 | -2.13% |
| 14052kB | 20431.50 | 20280.09 | -0.74% | 21439.50 | 21295.37 | -4.23% | 21171.90 | 21028.02 | -0.68% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswell_L3_stream](./images/accuracy/haswell/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 55514.12 | 54801.57 | -1.28% | 55807.38 | 55098.29 | -0.75% | 55673.81 | 54960.77 | -1.28% |
| 7192kB | 47942.68 | 47481.25 | -0.96% | 48569.19 | 48069.41 | -0.26% | 48234.34 | 47752.61 | -1.00% |
| 10622kB | 30936.26 | 30191.71 | -2.41% | 31620.09 | 30895.34 | -0.13% | 31380.15 | 30638.19 | -2.36% |
| 14052kB | 23243.52 | 22296.99 | -4.07% | 23442.14 | 22499.42 | -3.20% | 23359.76 | 22419.49 | -4.03% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswell_L3_store](./images/accuracy/haswell/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 48912.00 | 48696.64 | -0.44% | 49368.00 | 49123.67 | -0.43% | 49192.00 | 49016.04 | -0.36% |
| 7192kB | 41284.00 | 41142.91 | -0.34% | 42414.00 | 42298.38 | -2.46% | 41901.20 | 41767.97 | -0.32% |
| 10622kB | 29254.00 | 28442.64 | -2.77% | 33144.00 | 31972.90 | -9.29% | 31386.40 | 30254.71 | -3.61% |
| 14052kB | 25654.00 | 23904.44 | -6.82% | 26746.00 | 25036.11 | -2.41% | 26042.40 | 24306.94 | -6.66% |


