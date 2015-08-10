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
| BRANCH | load, triad, copy, stream, store |
| DATA | triad, copy, stream, store |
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
| 12kB | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% |
| 1MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 4MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 1GB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_triad](./images/accuracy/haswellEP/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_copy](./images/accuracy/haswellEP/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_stream](./images/accuracy/haswellEP/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% | 19.00 | 18.55 | -2.35% |
| 1MB | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% | 19.00 | 18.99 | -0.03% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_store](./images/accuracy/haswellEP/BRANCH_store.jpg)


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



![haswellEP_DATA_triad](./images/accuracy/haswellEP/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_copy](./images/accuracy/haswellEP/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_stream](./images/accuracy/haswellEP/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% | 2.00 | 2.00 | -0.20% |
| 1MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 4MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 1GB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_store](./images/accuracy/haswellEP/DATA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.01 | 7.09% | 0.00 | 0.01 | 7.09% | 0.00 | 0.01 | 7.09% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 31582.00 | 31797.37 | 0.68% | 31717.00 | 31932.36 | 0.25% | 31636.60 | 31851.58 | 0.68% |
| 129kB | 30573.00 | 30719.93 | 0.48% | 31671.00 | 31823.28 | 3.00% | 31427.80 | 31578.89 | 0.48% |
| 173kB | 31549.00 | 31656.82 | 0.34% | 31698.00 | 31805.97 | 0.13% | 31614.00 | 31721.72 | 0.34% |
| 217kB | 30644.00 | 30734.37 | 0.29% | 31483.00 | 31576.08 | 2.38% | 31136.00 | 31228.01 | 0.30% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 52491.25 | 54087.40 | 3.04% | 53193.75 | 54817.26 | 1.68% | 52951.50 | 54563.54 | 3.04% |
| 129kB | 51908.75 | 53032.33 | 2.16% | 53355.00 | 54901.33 | 0.60% | 52407.25 | 53713.30 | 2.49% |
| 173kB | 52707.50 | 54013.11 | 2.48% | 53455.00 | 54909.89 | 1.04% | 53063.25 | 54444.93 | 2.60% |
| 217kB | 51365.00 | 52509.08 | 2.23% | 53367.50 | 54780.01 | 1.61% | 52730.25 | 54049.75 | 2.50% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 60808.50 | 61100.82 | 0.48% | 61164.00 | 61458.62 | 0.10% | 61023.30 | 61316.74 | 0.48% |
| 129kB | 61471.50 | 61690.20 | 0.36% | 61771.50 | 61990.43 | 0.13% | 61624.20 | 61843.21 | 0.36% |
| 173kB | 61512.00 | 61676.52 | 0.27% | 61882.50 | 62048.13 | 0.33% | 61784.70 | 61949.99 | 0.27% |
| 217kB | 59604.00 | 59717.16 | 0.19% | 61666.50 | 61783.26 | 3.16% | 61043.70 | 61159.64 | 0.19% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 82596.60 | 83162.13 | 0.68% | 83211.25 | 83777.04 | 0.06% | 82858.20 | 83426.28 | 0.69% |
| 129kB | 83025.92 | 83412.41 | 0.47% | 83465.91 | 83838.36 | 0.06% | 83313.12 | 83698.32 | 0.46% |
| 173kB | 71268.88 | 71538.40 | 0.38% | 83485.91 | 83793.03 | 14.31% | 80919.31 | 81218.51 | 0.37% |
| 217kB | 82263.28 | 82523.38 | 0.32% | 83303.25 | 83563.12 | 0.94% | 82811.00 | 83072.63 | 0.32% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 46668.00 | 46794.52 | 0.27% | 46720.00 | 46847.40 | 0.16% | 46701.60 | 46828.55 | 0.27% |
| 129kB | 46770.00 | 46867.65 | 0.21% | 46784.00 | 46880.57 | 0.18% | 46777.60 | 46874.93 | 0.21% |
| 173kB | 46760.00 | 46824.15 | 0.14% | 46822.00 | 46886.06 | 0.00% | 46800.40 | 46864.68 | 0.14% |
| 217kB | 45434.00 | 45490.85 | 0.13% | 46790.00 | 46849.56 | 2.78% | 46264.80 | 46323.43 | 0.13% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 27838.00 | 27857.00 | 0.07% | 27971.00 | 27989.45 | 0.41% | 27930.00 | 27949.01 | 0.07% |
| 7192kB | 27976.00 | 27985.31 | 0.03% | 28009.00 | 28017.91 | 0.08% | 27993.80 | 28002.81 | 0.03% |
| 10622kB | 27990.00 | 27997.90 | 0.03% | 28008.00 | 28016.15 | 0.04% | 27997.60 | 28005.84 | 0.03% |
| 14052kB | 27708.00 | 27715.78 | 0.03% | 27958.00 | 27966.25 | 0.87% | 27828.00 | 27836.15 | 0.03% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 42018.83 | 34438.74 | -18.04% | 42104.14 | 34625.03 | -17.60% | 42060.68 | 34523.20 | -17.92% |
| 7192kB | 40580.52 | 33373.60 | -17.76% | 41247.02 | 33940.22 | -16.36% | 40991.08 | 33636.56 | -17.94% |
| 10622kB | 39660.75 | 32595.60 | -17.81% | 41552.28 | 34287.67 | -13.55% | 40618.38 | 33505.43 | -17.51% |
| 14052kB | 35216.53 | 29275.83 | -16.87% | 38127.80 | 31292.16 | -11.14% | 36608.71 | 30379.25 | -17.02% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 41638.50 | 35649.09 | -14.38% | 41709.00 | 35766.80 | -14.10% | 41684.40 | 35704.88 | -14.34% |
| 7192kB | 41632.50 | 35541.47 | -14.63% | 41733.00 | 35734.21 | -14.17% | 41677.80 | 35639.45 | -14.49% |
| 10622kB | 41695.50 | 35632.87 | -14.54% | 41755.50 | 35736.08 | -14.29% | 41717.70 | 35664.39 | -14.51% |
| 14052kB | 40452.00 | 34142.78 | -15.60% | 41359.50 | 35210.51 | -12.96% | 40824.00 | 34604.92 | -15.23% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 43961.01 | 40636.44 | -7.56% | 44064.98 | 41742.75 | -5.05% | 44007.40 | 41025.05 | -6.78% |
| 7192kB | 43890.36 | 41148.30 | -6.25% | 43994.33 | 41669.77 | -5.06% | 43947.94 | 41493.28 | -5.59% |
| 10622kB | 43781.05 | 40565.45 | -7.34% | 44026.32 | 41732.93 | -4.68% | 43927.42 | 41293.67 | -6.00% |
| 14052kB | 42144.13 | 39437.52 | -6.42% | 43086.56 | 40203.60 | -4.60% | 42655.20 | 39908.89 | -6.44% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 41596.00 | 32785.42 | -21.18% | 41620.00 | 32861.50 | -21.00% | 41607.60 | 32837.32 | -21.08% |
| 7192kB | 41564.00 | 32760.72 | -21.18% | 41626.00 | 32925.55 | -20.78% | 41601.60 | 32854.19 | -21.03% |
| 10622kB | 41618.00 | 32846.86 | -21.08% | 41628.00 | 32863.07 | -21.04% | 41623.20 | 32857.78 | -21.06% |
| 14052kB | 39126.00 | 30057.48 | -23.18% | 41476.00 | 32670.92 | -16.50% | 40859.20 | 31934.16 | -21.84% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 14985.00 | 15009.33 | 0.16% | 15143.00 | 15166.95 | 0.88% | 15032.40 | 15057.25 | 0.17% |
| 435096kB | 14994.00 | 15019.92 | 0.17% | 15024.00 | 15048.03 | 0.03% | 15009.40 | 15034.18 | 0.17% |
| 641329kB | 14944.00 | 14969.36 | 0.17% | 15134.00 | 15159.03 | 1.09% | 15012.20 | 15036.93 | 0.16% |
| 847562kB | 14973.00 | 14999.31 | 0.18% | 15018.00 | 15042.63 | 0.12% | 15003.70 | 15028.73 | 0.17% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18313.75 | 18338.04 | 0.13% | 18466.25 | 18489.78 | 0.69% | 18370.62 | 18394.68 | 0.13% |
| 435096kB | 18340.00 | 18363.99 | 0.13% | 18496.25 | 18521.36 | 0.72% | 18421.25 | 18445.25 | 0.13% |
| 641329kB | 18337.50 | 18361.71 | 0.13% | 18432.50 | 18455.36 | 0.38% | 18379.75 | 18403.27 | 0.13% |
| 847562kB | 18277.50 | 18300.58 | 0.13% | 18343.75 | 18366.99 | 0.24% | 18313.50 | 18337.08 | 0.13% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18693.00 | 18717.94 | 0.13% | 18828.00 | 18853.37 | 0.58% | 18788.40 | 18813.93 | 0.14% |
| 435096kB | 18778.50 | 18803.82 | 0.13% | 18876.00 | 18902.22 | 0.38% | 18827.10 | 18852.61 | 0.14% |
| 641329kB | 18757.50 | 18784.06 | 0.14% | 18849.00 | 18872.81 | 0.34% | 18820.95 | 18846.24 | 0.13% |
| 847562kB | 18775.50 | 18801.93 | 0.14% | 18838.50 | 18863.32 | 0.19% | 18798.60 | 18824.76 | 0.14% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18432.87 | 18455.96 | 0.13% | 18636.87 | 18661.88 | 0.97% | 18535.94 | 18560.01 | 0.13% |
| 435096kB | 18455.54 | 18478.18 | 0.12% | 18587.54 | 18609.68 | 0.59% | 18503.80 | 18527.81 | 0.13% |
| 641329kB | 18464.87 | 18487.38 | 0.12% | 18546.20 | 18569.68 | 0.32% | 18496.34 | 18519.07 | 0.12% |
| 847562kB | 18451.54 | 18473.51 | 0.12% | 18499.54 | 18521.05 | 0.14% | 18475.40 | 18496.81 | 0.12% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 18580.00 | 18604.75 | 0.13% | 18710.00 | 18735.89 | 0.56% | 18670.20 | 18695.59 | 0.14% |
| 435096kB | 18672.00 | 18698.35 | 0.14% | 18760.00 | 18786.81 | 0.33% | 18726.00 | 18751.88 | 0.14% |
| 641329kB | 18650.00 | 18675.30 | 0.14% | 18752.00 | 18779.04 | 0.41% | 18691.00 | 18716.79 | 0.14% |
| 847562kB | 18604.00 | 18641.80 | 0.20% | 18724.00 | 18748.67 | 0.44% | 18670.00 | 18697.97 | 0.15% |


