# Accuracy Tests for Intel Xeon Haswell EN/EP/EX processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU E5-2695 v3 @ 2.30GHz<br>
CPU stepping: 2<br>
Sockets: 2<br>
Cores per socket: 14<br>
Threads per core: 2<br>
Total number of processing units: 56<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| BRANCH | load, triad, copy, store, stream |
| DATA | triad, copy, stream, store |
| FLOPS_AVX | ddot_avx, triad_avx, striad_avx, daxpy_avx |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |
| MEM | load, triad, copy, stream, store |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_load](./images/accuracy/haswellEP/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | 0.34% |
| 1MB | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_triad](./images/accuracy/haswellEP/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | 1.32% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | 0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_copy](./images/accuracy/haswellEP/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | 0.31% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_store](./images/accuracy/haswellEP/BRANCH_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.21% |
| 1MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_stream](./images/accuracy/haswellEP/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | 0.95% |
| 1MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | 0.01% |
| 4MB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_triad](./images/accuracy/haswellEP/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | 0.56% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | 0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_copy](./images/accuracy/haswellEP/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.42% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_stream](./images/accuracy/haswellEP/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | 0.16% |
| 1MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 4MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 1GB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_store](./images/accuracy/haswellEP/DATA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.01 | 0.00% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |


### Verification of Group FLOPS_AVX

#### Verification of Group FLOPS_AVX with Test ddot_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_ddot_avx](./images/accuracy/haswellEP/FLOPS_AVX_ddot_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 8208.00 | 8220.16 | 0.15% | 8216.00 | 8228.88 | 0.16% | 8208.10 | 8220.59 | 0.14% |
| 128kB | 7943.00 | 7945.76 | 0.03% | 7950.00 | 7953.72 | 0.05% | 7951.80 | 7955.04 | 0.04% |
| 2MB | 4773.00 | 4773.59 | 0.01% | 4771.00 | 4772.26 | 0.03% | 4771.20 | 4772.15 | 0.02% |
| 1GB | 2114.00 | 2114.47 | 0.02% | 2111.00 | 2112.28 | 0.06% | 2111.60 | 2112.53 | 0.04% |


#### Verification of Group FLOPS_AVX with Test triad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_triad_avx](./images/accuracy/haswellEP/FLOPS_AVX_triad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 10312.00 | 10314.10 | 0.02% | 10315.00 | 10318.02 | 0.03% | 10328.50 | 10330.95 | 0.02% |
| 128kB | 3984.00 | 3984.46 | 0.01% | 3974.00 | 3975.03 | 0.03% | 3977.00 | 3977.73 | 0.02% |
| 2MB | 2097.00 | 2097.24 | 0.01% | 2092.00 | 2093.15 | 0.05% | 2095.60 | 2096.26 | 0.03% |
| 1GB | 873.00 | 873.15 | 0.02% | 871.00 | 871.85 | 0.10% | 872.40 | 872.91 | 0.05% |


#### Verification of Group FLOPS_AVX with Test striad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_striad_avx](./images/accuracy/haswellEP/FLOPS_AVX_striad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 14582.00 | 14585.32 | 0.02% | 14582.00 | 14585.95 | 0.03% | 14581.10 | 14584.81 | 0.02% |
| 128kB | 4878.00 | 4878.52 | 0.01% | 4855.00 | 4856.30 | 0.03% | 4868.60 | 4869.68 | 0.02% |
| 2MB | 2624.00 | 2624.31 | 0.01% | 2627.00 | 2628.14 | 0.04% | 2626.00 | 2626.65 | 0.02% |
| 1GB | 1097.00 | 1097.19 | 0.02% | 1100.00 | 1100.96 | 0.09% | 1098.30 | 1099.01 | 0.06% |


#### Verification of Group FLOPS_AVX with Test daxpy_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_daxpy_avx](./images/accuracy/haswellEP/FLOPS_AVX_daxpy_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 15067.00 | 15069.54 | 0.02% | 15031.00 | 15034.56 | 0.02% | 15063.50 | 15066.69 | 0.02% |
| 128kB | 5829.00 | 5829.64 | 0.01% | 5832.00 | 5833.48 | 0.03% | 5832.10 | 5833.17 | 0.02% |
| 2MB | 3541.00 | 3541.42 | 0.01% | 3542.00 | 3543.32 | 0.04% | 3539.70 | 3540.66 | 0.02% |
| 1GB | 1476.00 | 1476.28 | 0.02% | 1476.00 | 1477.21 | 0.08% | 1476.00 | 1476.70 | 0.04% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 31635.00 | 31848.41 | 0.67% | 31582.00 | 31797.37 | 0.68% | 31636.60 | 31851.58 | 0.54% |
| 129kB | 31607.00 | 31758.83 | 0.48% | 31654.00 | 31806.35 | 0.48% | 31427.80 | 31578.89 | 0.38% |
| 173kB | 31594.00 | 31701.40 | 0.34% | 31559.00 | 31666.62 | 0.34% | 31614.00 | 31721.72 | 0.27% |
| 217kB | 30644.00 | 30734.37 | 0.29% | 31422.00 | 31515.06 | 0.30% | 31136.00 | 31228.01 | 0.24% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 52720.00 | 54293.33 | 2.98% | 53176.25 | 54811.09 | 3.07% | 52951.50 | 54563.54 | 2.43% |
| 129kB | 51908.75 | 53032.33 | 2.16% | 52401.25 | 53768.99 | 2.61% | 52407.25 | 53713.30 | 1.91% |
| 173kB | 52707.50 | 54013.11 | 2.48% | 53455.00 | 54909.89 | 2.72% | 53063.25 | 54444.93 | 2.07% |
| 217kB | 51365.00 | 52509.08 | 2.23% | 53367.50 | 54780.01 | 2.65% | 52730.25 | 54049.75 | 1.99% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 60997.50 | 61289.91 | 0.48% | 61090.50 | 61384.54 | 0.48% | 61023.30 | 61316.74 | 0.38% |
| 129kB | 61771.50 | 61990.43 | 0.35% | 61740.00 | 61959.62 | 0.36% | 61624.20 | 61843.21 | 0.28% |
| 173kB | 61819.50 | 61984.84 | 0.27% | 61833.00 | 61998.45 | 0.27% | 61784.70 | 61949.99 | 0.21% |
| 217kB | 61666.50 | 61783.26 | 0.19% | 61126.50 | 61243.43 | 0.19% | 61043.70 | 61159.64 | 0.15% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 83211.25 | 83777.04 | 0.68% | 82887.26 | 83458.34 | 0.69% | 82858.20 | 83426.28 | 0.55% |
| 129kB | 83465.91 | 83838.36 | 0.45% | 83425.91 | 83817.53 | 0.47% | 83313.12 | 83698.32 | 0.37% |
| 173kB | 83123.26 | 83427.80 | 0.37% | 71268.88 | 71538.40 | 0.38% | 80919.31 | 81218.51 | 0.30% |
| 217kB | 83303.25 | 83563.12 | 0.31% | 82976.59 | 83242.42 | 0.32% | 82811.00 | 83072.63 | 0.25% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 46714.00 | 46840.49 | 0.27% | 46692.00 | 46819.32 | 0.27% | 46701.60 | 46828.55 | 0.22% |
| 129kB | 46784.00 | 46880.57 | 0.21% | 46770.00 | 46867.65 | 0.21% | 46777.60 | 46874.93 | 0.17% |
| 173kB | 46822.00 | 46886.06 | 0.14% | 46804.00 | 46868.80 | 0.14% | 46800.40 | 46864.68 | 0.11% |
| 217kB | 45434.00 | 45490.85 | 0.13% | 46694.00 | 46753.72 | 0.13% | 46264.80 | 46323.43 | 0.10% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 27971.00 | 27989.45 | 0.07% | 27838.00 | 27857.00 | 0.07% | 27930.00 | 27949.01 | 0.05% |
| 7192kB | 28001.00 | 28009.43 | 0.03% | 27976.00 | 27985.31 | 0.03% | 27993.80 | 28002.81 | 0.03% |
| 10622kB | 27990.00 | 27997.90 | 0.03% | 27991.00 | 27999.61 | 0.03% | 27997.60 | 28005.84 | 0.02% |
| 14052kB | 27708.00 | 27715.78 | 0.03% | 27730.00 | 27738.34 | 0.03% | 27828.00 | 27836.15 | 0.02% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 42018.83 | 34625.03 | -17.60% | 42040.15 | 34438.74 | -18.08% | 42060.68 | 34523.20 | 14.33% |
| 7192kB | 41208.36 | 33940.22 | -17.64% | 41131.05 | 33624.64 | -18.25% | 40991.08 | 33636.56 | 14.28% |
| 10622kB | 41201.70 | 34214.80 | -16.96% | 40931.10 | 33687.16 | -17.70% | 40618.38 | 33505.43 | 13.92% |
| 14052kB | 35959.01 | 29980.84 | -16.62% | 38127.80 | 31292.16 | -17.93% | 36608.71 | 30379.25 | 13.79% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 41686.50 | 35766.80 | -14.20% | 41709.00 | 35649.09 | -14.53% | 41684.40 | 35704.88 | 11.51% |
| 7192kB | 41718.00 | 35734.21 | -14.34% | 41632.50 | 35541.47 | -14.63% | 41677.80 | 35639.45 | 11.58% |
| 10622kB | 41695.50 | 35736.08 | -14.29% | 41755.50 | 35652.26 | -14.62% | 41717.70 | 35664.39 | 11.61% |
| 14052kB | 41359.50 | 35210.51 | -14.87% | 40509.00 | 34178.28 | -15.63% | 40824.00 | 34604.92 | 12.23% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 44064.98 | 41742.75 | -5.27% | 43962.34 | 40662.99 | -7.50% | 44007.40 | 41025.05 | 5.27% |
| 7192kB | 43890.36 | 41669.77 | -5.06% | 43994.33 | 41148.30 | -6.47% | 43947.94 | 41493.28 | 4.50% |
| 10622kB | 44026.32 | 41732.93 | -5.21% | 43781.05 | 40565.45 | -7.34% | 43927.42 | 41293.67 | 4.73% |
| 14052kB | 42742.64 | 40097.80 | -6.19% | 42508.04 | 39638.03 | -6.75% | 42655.20 | 39908.89 | 5.21% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 41608.00 | 32858.54 | -21.03% | 41596.00 | 32785.42 | -21.18% | 41607.60 | 32837.32 | 16.87% |
| 7192kB | 41620.00 | 32925.55 | -20.89% | 41588.00 | 32821.86 | -21.08% | 41601.60 | 32854.19 | 16.79% |
| 10622kB | 41622.00 | 32863.07 | -21.04% | 41622.00 | 32846.86 | -21.08% | 41623.20 | 32857.78 | 16.85% |
| 14052kB | 41476.00 | 32670.92 | -21.23% | 41130.00 | 32151.21 | -21.83% | 40859.20 | 31934.16 | 17.22% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 15027.00 | 15050.47 | 0.16% | 14999.00 | 15025.30 | 0.18% | 15032.40 | 15057.25 | 0.15% |
| 435096kB | 15018.00 | 15041.37 | 0.16% | 15010.00 | 15036.11 | 0.17% | 15009.40 | 15034.18 | 0.15% |
| 641329kB | 15019.00 | 15042.55 | 0.16% | 14986.00 | 15012.48 | 0.18% | 15012.20 | 15036.93 | 0.15% |
| 847562kB | 15015.00 | 15039.23 | 0.16% | 15003.00 | 15028.86 | 0.17% | 15003.70 | 15028.73 | 0.15% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18466.25 | 18489.78 | 0.13% | 18338.75 | 18363.91 | 0.14% | 18370.62 | 18394.68 | 0.12% |
| 435096kB | 18432.50 | 18454.97 | 0.12% | 18496.25 | 18521.36 | 0.14% | 18421.25 | 18445.25 | 0.12% |
| 641329kB | 18406.25 | 18428.43 | 0.12% | 18382.50 | 18408.10 | 0.14% | 18379.75 | 18403.27 | 0.12% |
| 847562kB | 18333.75 | 18356.00 | 0.12% | 18322.50 | 18347.19 | 0.13% | 18313.50 | 18337.08 | 0.12% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18807.00 | 18830.92 | 0.13% | 18727.50 | 18753.95 | 0.14% | 18788.40 | 18813.93 | 0.12% |
| 435096kB | 18871.50 | 18895.84 | 0.13% | 18790.50 | 18817.49 | 0.14% | 18827.10 | 18852.61 | 0.12% |
| 641329kB | 18847.50 | 18871.21 | 0.13% | 18801.00 | 18827.99 | 0.14% | 18820.95 | 18846.24 | 0.12% |
| 847562kB | 18789.00 | 18813.07 | 0.13% | 18775.50 | 18803.52 | 0.15% | 18798.60 | 18824.76 | 0.13% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18626.20 | 18649.18 | 0.12% | 18542.20 | 18567.44 | 0.14% | 18535.94 | 18560.01 | 0.12% |
| 435096kB | 18587.54 | 18609.68 | 0.12% | 18476.87 | 18506.30 | 0.16% | 18503.80 | 18527.81 | 0.12% |
| 641329kB | 18472.87 | 18494.62 | 0.12% | 18482.20 | 18506.27 | 0.13% | 18496.34 | 18519.07 | 0.11% |
| 847562kB | 18467.54 | 18487.70 | 0.11% | 18494.20 | 18516.41 | 0.12% | 18475.40 | 18496.81 | 0.10% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18698.00 | 18722.49 | 0.13% | 18704.00 | 18729.96 | 0.14% | 18670.20 | 18695.59 | 0.12% |
| 435096kB | 18696.00 | 18719.92 | 0.13% | 18754.00 | 18781.63 | 0.15% | 18726.00 | 18751.88 | 0.12% |
| 641329kB | 18678.00 | 18703.13 | 0.13% | 18694.00 | 18721.34 | 0.15% | 18691.00 | 18716.79 | 0.13% |
| 847562kB | 18724.00 | 18748.22 | 0.13% | 18604.00 | 18649.72 | 0.25% | 18670.00 | 18697.97 | 0.14% |


