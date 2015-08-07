# Accuracy Tests for Intel Xeon SandyBridge EN/EP processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU E5-2687W 0 @ 3.10GHz<br>
CPU stepping: 7<br>
Sockets: 2<br>
Cores per socket: 8<br>
Threads per core: 2<br>
Total number of processing units: 32<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| BRANCH | load, triad, copy, stream, store |
| DATA | triad, copy, stream, store |
| FLOPS_AVX | triad_avx |
| FLOPS_DP | triad, stream |
| FLOPS_SP | sum |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |
| MEM | load, triad, copy, stream, store |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_load](./images/accuracy/sandybridgeEP/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% |
| 1MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 4MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 1GB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_triad](./images/accuracy/sandybridgeEP/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_copy](./images/accuracy/sandybridgeEP/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_stream](./images/accuracy/sandybridgeEP/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% |
| 1MB | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_store](./images/accuracy/sandybridgeEP/BRANCH_store.jpg)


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



![sandybridgeEP_DATA_triad](./images/accuracy/sandybridgeEP/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_DATA_copy](./images/accuracy/sandybridgeEP/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_DATA_stream](./images/accuracy/sandybridgeEP/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% |
| 1MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 4MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 1GB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_DATA_store](./images/accuracy/sandybridgeEP/DATA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.01 | 7.08% | 0.00 | 0.01 | 7.05% | 0.00 | 0.01 | 7.08% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |


### Verification of Group FLOPS_AVX

#### Verification of Group FLOPS_AVX with Test triad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_FLOPS_AVX_triad_avx](./images/accuracy/sandybridgeEP/FLOPS_AVX_triad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 4868.00 | 4869.10 | 0.02% | 4874.00 | 4875.19 | 0.10% | 4871.00 | 4872.02 | 0.02% |
| 128kB | 2831.00 | 2831.67 | 0.02% | 2992.00 | 2992.63 | 5.36% | 2969.70 | 2970.49 | 0.03% |
| 2MB | 2118.00 | 2119.12 | 0.05% | 2121.00 | 2121.57 | 0.09% | 2119.50 | 2120.35 | 0.04% |
| 1GB | 1028.00 | 1029.65 | 0.16% | 1036.00 | 1037.34 | 0.61% | 1032.50 | 1033.93 | 0.14% |


### Verification of Group FLOPS_DP

#### Verification of Group FLOPS_DP with Test triad


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![sandybridgeEP_FLOPS_DP_triad](./images/accuracy/sandybridgeEP/FLOPS_DP_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3632.00 | 3633.37 | 0.04% | 3646.00 | 3647.26 | 0.35% | 3643.40 | 3644.45 | 0.03% |
| 24kB | 3707.00 | 3708.18 | 0.03% | 3716.00 | 3716.64 | 0.21% | 3712.40 | 3713.49 | 0.03% |
| 128kB | 2824.00 | 3304.47 | 17.01% | 2840.00 | 3329.18 | 16.35% | 2832.30 | 3316.67 | 17.10% |
| 2MB | 2003.00 | 2636.51 | 31.63% | 2004.00 | 2639.67 | 31.56% | 2003.50 | 2638.63 | 31.70% |
| 1GB | 1018.00 | 1313.93 | 29.07% | 1021.00 | 1322.79 | 28.69% | 1020.30 | 1318.96 | 29.27% |


#### Verification of Group FLOPS_DP with Test stream


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![sandybridgeEP_FLOPS_DP_stream](./images/accuracy/sandybridgeEP/FLOPS_DP_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 8144.00 | 8146.96 | 0.04% | 8152.00 | 8155.16 | 0.06% | 8147.20 | 8150.46 | 0.04% |
| 24kB | 8378.00 | 8380.85 | 0.03% | 8397.00 | 8399.24 | 0.19% | 8390.50 | 8393.04 | 0.03% |
| 128kB | 5189.00 | 6645.46 | 28.07% | 5268.00 | 6693.86 | 26.15% | 5232.00 | 6673.42 | 27.55% |
| 2MB | 2899.00 | 4876.79 | 68.22% | 2909.00 | 4893.19 | 67.64% | 2904.40 | 4885.41 | 68.21% |
| 1GB | 1276.00 | 2482.62 | 94.56% | 1280.00 | 2550.46 | 93.95% | 1278.30 | 2515.44 | 96.78% |


### Verification of Group FLOPS_SP

#### Verification of Group FLOPS_SP with Test sum


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_FLOPS_SP_sum](./images/accuracy/sandybridgeEP/FLOPS_SP_sum.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 14889.00 | 14891.29 | 0.02% | 14930.00 | 14932.69 | 0.26% | 14922.40 | 14924.80 | 0.02% |
| 128kB | 12101.00 | 12228.88 | 1.06% | 12139.00 | 12280.64 | 0.74% | 12121.80 | 12264.56 | 1.18% |
| 2MB | 7975.00 | 8439.61 | 5.83% | 8424.00 | 8913.16 | 0.19% | 8371.60 | 8859.08 | 5.82% |
| 1GB | 3594.00 | 3692.86 | 2.75% | 3616.00 | 3714.60 | 2.13% | 3610.50 | 3709.48 | 2.74% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![sandybridgeEP_L2_load](./images/accuracy/sandybridgeEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 33821.00 | 34055.94 | 0.69% | 33962.00 | 34197.17 | 0.28% | 33872.80 | 34107.49 | 0.69% |
| 129kB | 33794.00 | 33958.96 | 0.49% | 33936.00 | 34100.95 | 0.07% | 33882.60 | 34047.41 | 0.49% |
| 173kB | 31551.00 | 31662.08 | 0.35% | 33833.00 | 33950.84 | 6.42% | 33313.00 | 33429.34 | 0.35% |
| 217kB | 31825.00 | 31909.76 | 0.27% | 33737.00 | 33826.67 | 5.42% | 32611.80 | 32698.70 | 0.27% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![sandybridgeEP_L2_triad](./images/accuracy/sandybridgeEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 56331.25 | 57787.97 | 2.59% | 56806.25 | 58370.09 | 1.73% | 56658.25 | 58196.38 | 2.71% |
| 129kB | 56430.00 | 57731.14 | 2.31% | 56900.00 | 58327.41 | 1.46% | 56735.50 | 58118.88 | 2.44% |
| 173kB | 53758.75 | 54937.50 | 2.19% | 56838.75 | 58110.45 | 3.34% | 56044.00 | 57272.49 | 2.19% |
| 217kB | 55222.50 | 56253.07 | 1.87% | 56706.25 | 57884.49 | 0.80% | 56193.00 | 57309.85 | 1.99% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![sandybridgeEP_L2_copy](./images/accuracy/sandybridgeEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 67245.00 | 67561.67 | 0.47% | 67689.00 | 68008.03 | 0.19% | 67493.70 | 67811.11 | 0.47% |
| 129kB | 68089.50 | 68334.05 | 0.36% | 68593.50 | 68838.79 | 0.38% | 68335.50 | 68580.50 | 0.36% |
| 173kB | 67744.50 | 67927.65 | 0.27% | 68283.00 | 68468.27 | 0.52% | 67970.10 | 68154.04 | 0.27% |
| 217kB | 64779.00 | 64902.03 | 0.19% | 67987.50 | 68116.89 | 4.54% | 67243.20 | 67371.15 | 0.19% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![sandybridgeEP_L2_stream](./images/accuracy/sandybridgeEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 83408.58 | 84023.29 | 0.74% | 84668.55 | 85313.00 | 0.76% | 84195.76 | 84830.61 | 0.75% |
| 129kB | 83161.92 | 83585.81 | 0.51% | 84009.90 | 84457.03 | 0.50% | 83546.44 | 83982.72 | 0.52% |
| 173kB | 82172.61 | 82511.52 | 0.41% | 83537.91 | 83889.59 | 1.23% | 82850.46 | 83191.20 | 0.41% |
| 217kB | 78883.36 | 79139.69 | 0.32% | 82919.26 | 83203.79 | 4.56% | 81300.63 | 81573.63 | 0.34% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![sandybridgeEP_L2_store](./images/accuracy/sandybridgeEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 53494.00 | 53681.03 | 0.35% | 53532.00 | 53718.56 | 0.28% | 53510.00 | 53696.11 | 0.35% |
| 129kB | 53650.00 | 53788.99 | 0.26% | 53664.00 | 53802.46 | 0.23% | 53656.40 | 53795.27 | 0.26% |
| 173kB | 53406.00 | 53499.47 | 0.18% | 53616.00 | 53710.64 | 0.22% | 53522.80 | 53616.85 | 0.18% |
| 217kB | 52548.00 | 52629.55 | 0.16% | 53586.00 | 53670.92 | 1.78% | 53157.60 | 53240.76 | 0.16% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 4376kB, 8420kB, 12464kB, 16508kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 4376kB and so on.



![sandybridgeEP_L3_load](./images/accuracy/sandybridgeEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 4376kB | 24346.00 | 24166.82 | -0.74% | 24356.00 | 24178.05 | -0.69% | 24351.60 | 24173.91 | -0.73% |
| 8420kB | 23253.00 | 23080.08 | -0.74% | 24542.00 | 24359.76 | -4.76% | 24275.80 | 24095.32 | -0.74% |
| 12464kB | 24564.00 | 24374.48 | -0.77% | 24590.00 | 24402.43 | -0.66% | 24577.80 | 24389.73 | -0.77% |
| 16508kB | 23748.00 | 23566.21 | -0.77% | 24527.00 | 24340.90 | -2.50% | 24236.60 | 24053.29 | -0.76% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 4376kB, 8420kB, 12464kB, 16508kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 4376kB and so on.



![sandybridgeEP_L3_triad](./images/accuracy/sandybridgeEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 4376kB | 42348.08 | 34985.23 | -17.39% | 42438.72 | 35070.09 | -17.19% | 42402.20 | 35033.31 | -17.38% |
| 8420kB | 42444.05 | 35063.05 | -17.39% | 42449.39 | 35069.56 | -17.37% | 42446.99 | 35066.14 | -17.39% |
| 12464kB | 42644.00 | 35112.04 | -17.66% | 42741.31 | 35159.69 | -17.55% | 42675.46 | 35131.30 | -17.68% |
| 16508kB | 37273.35 | 30688.78 | -17.67% | 40620.51 | 33400.90 | -10.39% | 38953.46 | 32050.49 | -17.72% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 4376kB, 8420kB, 12464kB, 16508kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 4376kB and so on.



![sandybridgeEP_L3_copy](./images/accuracy/sandybridgeEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 4376kB | 42618.00 | 34646.05 | -18.71% | 43138.50 | 36179.29 | -15.11% | 42734.40 | 34963.39 | -18.18% |
| 8420kB | 42936.00 | 35549.43 | -17.20% | 42990.00 | 35597.70 | -17.09% | 42970.50 | 35582.47 | -17.19% |
| 12464kB | 43078.50 | 35876.69 | -16.72% | 43105.50 | 35899.54 | -16.66% | 43091.40 | 35887.34 | -16.72% |
| 16508kB | 41773.50 | 34886.45 | -16.49% | 43048.50 | 35956.95 | -13.92% | 42459.00 | 35461.74 | -16.48% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 4376kB, 8420kB, 12464kB, 16508kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 4376kB and so on.



![sandybridgeEP_L3_stream](./images/accuracy/sandybridgeEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 4376kB | 46061.82 | 41879.96 | -9.08% | 46121.80 | 41937.80 | -8.95% | 46094.07 | 41909.03 | -9.08% |
| 8420kB | 46215.11 | 42013.79 | -9.09% | 46320.42 | 42079.84 | -8.95% | 46253.50 | 42041.08 | -9.11% |
| 12464kB | 46409.73 | 42137.23 | -9.21% | 46472.38 | 42196.67 | -9.08% | 46452.92 | 42177.75 | -9.20% |
| 16508kB | 38823.62 | 34781.88 | -10.41% | 44863.45 | 40605.44 | -4.59% | 42374.74 | 38201.62 | -9.85% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 4376kB, 8420kB, 12464kB, 16508kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 4376kB and so on.



![sandybridgeEP_L3_store](./images/accuracy/sandybridgeEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 4376kB | 45168.00 | 36575.17 | -19.02% | 45326.00 | 36900.72 | -18.30% | 45232.40 | 36709.98 | -18.84% |
| 8420kB | 45276.00 | 36804.75 | -18.71% | 45302.00 | 36834.07 | -18.65% | 45293.20 | 36820.76 | -18.71% |
| 12464kB | 45302.00 | 36857.83 | -18.64% | 45330.00 | 36884.95 | -18.58% | 45319.60 | 36873.51 | -18.64% |
| 16508kB | 43658.00 | 35306.23 | -19.13% | 45300.00 | 36863.06 | -15.56% | 44913.20 | 36502.99 | -18.73% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 232243kB, 437862kB, 643481kB, 849100kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 232243kB and so on.



![sandybridgeEP_MEM_load](./images/accuracy/sandybridgeEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 232243kB | 12702.00 | 12738.75 | 0.29% | 12717.00 | 12751.39 | 0.17% | 12711.00 | 12745.65 | 0.27% |
| 437862kB | 12693.00 | 12729.78 | 0.29% | 12725.00 | 12759.07 | 0.04% | 12713.70 | 12749.32 | 0.28% |
| 643481kB | 12704.00 | 12737.81 | 0.27% | 12722.00 | 12756.41 | 0.12% | 12712.20 | 12746.62 | 0.27% |
| 849100kB | 12707.00 | 12741.34 | 0.27% | 12725.00 | 12758.77 | 0.13% | 12717.90 | 12752.62 | 0.27% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 232243kB, 437862kB, 643481kB, 849100kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 232243kB and so on.



![sandybridgeEP_MEM_triad](./images/accuracy/sandybridgeEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 232243kB | 20220.00 | 20256.91 | 0.18% | 20435.00 | 20472.11 | 0.87% | 20316.62 | 20353.40 | 0.18% |
| 437862kB | 20295.00 | 20327.84 | 0.16% | 20442.50 | 20478.11 | 0.56% | 20327.75 | 20362.64 | 0.17% |
| 643481kB | 20318.75 | 20353.60 | 0.17% | 20382.50 | 20416.18 | 0.14% | 20348.88 | 20383.59 | 0.17% |
| 849100kB | 20300.00 | 20334.43 | 0.17% | 20400.00 | 20432.43 | 0.32% | 20349.88 | 20384.04 | 0.17% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 232243kB, 437862kB, 643481kB, 849100kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 232243kB and so on.



![sandybridgeEP_MEM_copy](./images/accuracy/sandybridgeEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 232243kB | 20683.50 | 20720.30 | 0.18% | 20778.00 | 20813.71 | 0.28% | 20725.80 | 20762.44 | 0.18% |
| 437862kB | 21270.00 | 21313.32 | 0.20% | 21646.50 | 21683.01 | 1.54% | 21595.05 | 21633.82 | 0.18% |
| 643481kB | 21004.50 | 21047.22 | 0.20% | 21667.50 | 21704.16 | 2.86% | 21104.40 | 21142.31 | 0.18% |
| 849100kB | 21303.00 | 21343.66 | 0.19% | 21357.00 | 21394.02 | 0.06% | 21334.35 | 21372.46 | 0.18% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 232243kB, 437862kB, 643481kB, 849100kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 232243kB and so on.



![sandybridgeEP_MEM_stream](./images/accuracy/sandybridgeEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 232243kB | 20851.48 | 20886.42 | 0.17% | 20884.81 | 20915.36 | 0.01% | 20867.34 | 20898.47 | 0.15% |
| 437862kB | 20808.81 | 20838.72 | 0.14% | 20835.48 | 20864.30 | 0.02% | 20821.48 | 20852.24 | 0.15% |
| 643481kB | 20663.48 | 20691.20 | 0.13% | 20732.81 | 20760.88 | 0.20% | 20690.42 | 20717.30 | 0.13% |
| 849100kB | 20899.48 | 20935.21 | 0.17% | 20950.14 | 20979.24 | 0.07% | 20925.34 | 20956.02 | 0.15% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 232243kB, 437862kB, 643481kB, 849100kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 232243kB and so on.



![sandybridgeEP_MEM_store](./images/accuracy/sandybridgeEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 232243kB | 21894.00 | 21932.24 | 0.17% | 22308.00 | 22345.21 | 1.68% | 22237.80 | 22276.13 | 0.17% |
| 437862kB | 22830.00 | 22868.34 | 0.17% | 22870.00 | 22906.89 | 0.01% | 22850.80 | 22889.43 | 0.17% |
| 643481kB | 22986.00 | 23028.06 | 0.18% | 23054.00 | 23092.08 | 0.11% | 23027.40 | 23066.40 | 0.17% |
| 849100kB | 23084.00 | 23127.77 | 0.19% | 23168.00 | 23206.91 | 0.17% | 23140.20 | 23179.04 | 0.17% |


