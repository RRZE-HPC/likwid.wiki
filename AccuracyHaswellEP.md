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
| MEM | load, triad, copy, stream, store |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |
| DATA | triad, copy, stream, store |
| BRANCH | load, triad, copy, stream, store |

For each varification group, the tests are performed twice. Once in a plain manner without measuring but calculating and scaling the resulting values and once through an instumented code with LIKWID.<br>


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 81367.00 | 6.69 | -99.99% | 81447.00 | 7.38 | -99.99% | 81409.80 | 6.90 | -99.99% |
| 128kB | 46705.00 | 6.86 | -99.99% | 54979.00 | 7.19 | -99.99% | 53524.50 | 7.05 | -99.99% |
| 2MB | 36535.00 | 6.70 | -99.98% | 36552.00 | 6.84 | -99.98% | 36542.40 | 6.76 | -99.98% |
| 1GB | 15796.00 | 15821.70 | 0.16% | 16061.00 | 16086.31 | -1.49% | 15998.50 | 16024.23 | 0.16% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 126030.00 | 6.72 | -99.99% | 126220.00 | 11.31 | -99.99% | 126101.38 | 7.38 | -99.99% |
| 128kB | 73952.50 | 7.17 | -99.99% | 74138.75 | 7.39 | -99.99% | 74041.38 | 7.26 | -99.99% |
| 2MB | 43108.75 | 6.72 | -99.98% | 43892.50 | 7.30 | -99.98% | 43798.12 | 6.91 | -99.98% |
| 1GB | 18581.25 | 18602.08 | 0.11% | 18702.50 | 18723.84 | -0.54% | 18654.62 | 18675.50 | 0.11% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 152310.00 | 6.79 | -100.00% | 153621.00 | 12.09 | -100.00% | 153457.35 | 7.49 | -100.00% |
| 128kB | 71035.50 | 6.70 | -99.99% | 78465.00 | 7.44 | -99.99% | 76990.65 | 6.87 | -99.99% |
| 2MB | 43911.00 | 6.72 | -99.98% | 44514.00 | 10.11 | -99.98% | 44288.55 | 7.17 | -99.98% |
| 1GB | 18499.50 | 18522.79 | 0.13% | 18606.00 | 18628.11 | -0.45% | 18542.55 | 18565.24 | 0.12% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 12kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 129100.44 | 6.69 | -99.99% | 130490.29 | 7.89 | -99.99% | 130263.66 | 7.11 | -99.99% |
| 128kB | 80506.23 | 6.73 | -99.99% | 83212.78 | 6.82 | -99.99% | 82516.39 | 6.77 | -99.99% |
| 2MB | 43931.23 | 6.67 | -99.98% | 44041.62 | 7.33 | -99.98% | 43981.37 | 6.83 | -99.98% |
| 1GB | 17734.22 | 17804.29 | 0.40% | 18041.45 | 18107.70 | -1.31% | 17890.23 | 17956.40 | 0.37% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 103446.00 | 6.75 | -99.99% | 103774.00 | 10.74 | -99.99% | 103727.20 | 7.41 | -99.99% |
| 128kB | 68180.00 | 6.77 | -99.99% | 69032.00 | 7.10 | -99.99% | 68844.20 | 6.94 | -99.99% |
| 2MB | 47656.00 | 6.91 | -99.99% | 47696.00 | 7.33 | -99.99% | 47680.60 | 7.16 | -99.98% |
| 1GB | 18132.00 | 18159.75 | 0.15% | 18268.00 | 18292.93 | -0.59% | 18177.20 | 18202.77 | 0.14% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 78918.00 | 0.24 | -100.00% | 78986.00 | 0.36 | -100.00% | 78957.40 | 0.29 | -100.00% |
| 1MB | 36423.00 | 36460.71 | 0.10% | 36514.00 | 36551.37 | -0.15% | 36484.20 | 36521.79 | 0.10% |
| 4MB | 36595.00 | 36608.41 | 0.04% | 36704.00 | 36717.10 | -0.26% | 36680.80 | 36694.15 | 0.04% |
| 1GB | 15993.00 | 15997.11 | 0.03% | 16071.00 | 16075.72 | -0.46% | 16034.20 | 16039.09 | 0.03% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 123408.75 | 0.43 | -100.00% | 123515.00 | 0.59 | -100.00% | 123483.75 | 0.54 | -100.00% |
| 1MB | 43817.50 | 43915.27 | 0.22% | 43913.75 | 44010.78 | 0.00% | 43860.50 | 43957.04 | 0.22% |
| 4MB | 43887.50 | 43977.63 | 0.21% | 43912.50 | 44002.84 | 0.15% | 43901.75 | 43991.05 | 0.20% |
| 1GB | 18580.00 | 18601.80 | 0.12% | 18710.00 | 18732.53 | -0.58% | 18639.50 | 18661.59 | 0.12% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 149376.00 | 0.57 | -100.00% | 149494.50 | 0.63 | -100.00% | 149435.40 | 0.60 | -100.00% |
| 1MB | 44485.50 | 44509.23 | 0.05% | 44562.00 | 44585.09 | -0.12% | 44512.80 | 44535.90 | 0.05% |
| 4MB | 43491.00 | 43509.62 | 0.04% | 44559.00 | 44578.70 | -2.36% | 44028.00 | 44045.98 | 0.04% |
| 1GB | 18516.00 | 18519.77 | 0.02% | 18616.50 | 18620.29 | -0.52% | 18556.50 | 18560.57 | 0.02% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 130374.58 | 0.21 | -100.00% | 130527.53 | 0.30 | -100.00% | 130489.23 | 0.25 | -100.00% |
| 1MB | 43884.68 | 44048.73 | 0.37% | 43955.17 | 44119.03 | 0.21% | 43930.70 | 44094.91 | 0.37% |
| 4MB | 41949.53 | 42108.83 | 0.38% | 43983.10 | 44153.19 | -4.26% | 43544.47 | 43710.08 | 0.38% |
| 1GB | 17570.63 | 17623.99 | 0.30% | 17935.05 | 17990.33 | -1.73% | 17772.52 | 17826.79 | 0.31% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 102978.00 | 0.19 | -100.00% | 103020.00 | 0.35 | -100.00% | 103007.20 | 0.27 | -100.00% |
| 1MB | 47560.00 | 47576.05 | 0.03% | 47664.00 | 47680.54 | -0.18% | 47623.60 | 47640.11 | 0.03% |
| 4MB | 47640.00 | 47655.02 | 0.03% | 47724.00 | 47730.69 | -0.14% | 47696.40 | 47704.82 | 0.02% |
| 1GB | 18184.00 | 18185.31 | 0.01% | 18198.00 | 18201.07 | -0.07% | 18191.20 | 18193.74 | 0.01% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 78947.00 | 0.06 | -100.00% | 78984.00 | 0.09 | -100.00% | 78973.80 | 0.07 | -100.00% |
| 1MB | 36323.00 | 36376.69 | 0.15% | 36525.00 | 36578.82 | -0.41% | 36472.00 | 36525.91 | 0.15% |
| 4MB | 36713.00 | 36716.39 | 0.01% | 36727.00 | 36730.51 | -0.03% | 36720.60 | 36724.13 | 0.01% |
| 1GB | 15964.00 | 15865.07 | -0.62% | 16053.00 | 15954.01 | -1.17% | 15999.60 | 15900.89 | -0.62% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 131627.08 | 0.06 | -100.00% | 131713.73 | 0.12 | -100.00% | 131684.94 | 0.09 | -100.00% |
| 1MB | 46728.32 | 41019.87 | -12.22% | 46754.97 | 41288.57 | -12.27% | 46738.18 | 41140.65 | -11.98% |
| 4MB | 46798.96 | 41145.16 | -12.08% | 46829.62 | 41240.18 | -12.14% | 46809.63 | 41185.32 | -12.02% |
| 1GB | 19828.38 | 17962.88 | -9.41% | 19945.68 | 18080.58 | -9.94% | 19885.16 | 18020.80 | -9.38% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 149394.00 | 0.06 | -100.00% | 149493.00 | 0.10 | -100.00% | 149463.90 | 0.08 | -100.00% |
| 1MB | 44431.50 | 42282.47 | -4.84% | 44524.50 | 42585.74 | -5.04% | 44484.90 | 42472.37 | -4.52% |
| 4MB | 44457.00 | 42123.19 | -5.25% | 44500.50 | 42337.74 | -5.34% | 44485.50 | 42269.93 | -4.98% |
| 1GB | 18475.50 | 17551.56 | -5.00% | 18541.50 | 17617.13 | -5.34% | 18500.10 | 17576.19 | -4.99% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 130421.13 | 0.05 | -100.00% | 130534.18 | 0.09 | -100.00% | 130483.91 | 0.07 | -100.00% |
| 1MB | 43887.34 | 41423.53 | -5.61% | 43980.44 | 41920.80 | -5.81% | 43953.31 | 41701.43 | -5.12% |
| 4MB | 43506.96 | 40390.58 | -7.16% | 43984.43 | 41761.77 | -8.17% | 43799.03 | 41210.64 | -5.91% |
| 1GB | 17762.15 | 17063.73 | -3.93% | 17871.21 | 17166.86 | -4.52% | 17840.89 | 17139.37 | -3.93% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 100934.00 | 0.05 | -100.00% | 103038.00 | 0.07 | -100.00% | 102597.60 | 0.05 | -100.00% |
| 1MB | 47628.00 | 47061.04 | -1.19% | 47660.00 | 47127.72 | -1.26% | 47645.20 | 47097.42 | -1.15% |
| 4MB | 47638.00 | 47061.52 | -1.21% | 47728.00 | 47194.96 | -1.40% | 47682.40 | 47130.43 | -1.16% |
| 1GB | 18174.00 | 16381.76 | -9.86% | 18196.00 | 16401.56 | -9.97% | 18184.00 | 16390.94 | -9.86% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_triad](./images/accuracy/haswellEP/DATA_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 3.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.96 | -1.40% | 3.00 | 2.96 | -1.40% | 3.00 | 2.96 | -1.40% |
| 1MB | 3.00 | 3.00 | -0.02% | 3.00 | 3.00 | -0.02% | 3.00 | 3.00 | -0.02% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_copy](./images/accuracy/haswellEP/DATA_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 1.06% | 1.00 | 1.01 | 1.06% | 1.00 | 1.01 | 1.06% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_stream](./images/accuracy/haswellEP/DATA_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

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

The table contains the values after scaling the original values up using the scaling factor 0.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.10 | 0.02 | -81.46% | 0.10 | 0.02 | -81.46% | 0.10 | 0.02 | -81.46% |
| 1MB | 0.10 | 0.00 | -99.77% | 0.10 | 0.00 | -99.77% | 0.10 | 0.00 | -99.77% |
| 4MB | 0.10 | 0.00 | -99.94% | 0.10 | 0.00 | -99.94% | 0.10 | 0.00 | -99.94% |
| 1GB | 0.10 | 0.00 | -100.00% | 0.10 | 0.00 | -100.00% | 0.10 | 0.00 | -100.00% |


### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_load](./images/accuracy/haswellEP/BRANCH_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 8.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% |
| 1MB | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% |
| 4MB | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% |
| 1GB | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% | 8.00 | 8.00 | 0.00% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_triad](./images/accuracy/haswellEP/BRANCH_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 19.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.39 | -3.22% | 19.00 | 18.39 | -3.22% | 19.00 | 18.39 | -3.22% |
| 1MB | 19.00 | 18.99 | -0.04% | 19.00 | 18.99 | -0.04% | 19.00 | 18.99 | -0.04% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_copy](./images/accuracy/haswellEP/BRANCH_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 11.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.92 | -0.76% | 11.00 | 10.92 | -0.76% | 11.00 | 10.92 | -0.76% |
| 1MB | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_stream](./images/accuracy/haswellEP/BRANCH_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 19.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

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

The table contains the values after scaling the original values up using the scaling factor 7.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.04 | 0.53% | 7.00 | 7.04 | 0.53% | 7.00 | 7.04 | 0.53% |
| 1MB | 7.00 | 7.00 | 0.01% | 7.00 | 7.00 | 0.01% | 7.00 | 7.00 | 0.01% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
