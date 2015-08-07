# Accuracy Tests for Intel Westmere EX processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU E7- 4870  @ 2.40GHz<br>
CPU stepping: 2<br>
Sockets: 4<br>
Cores per socket: 10<br>
Threads per core: 2<br>
Total number of processing units: 80<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| MEM | load, triad, copy, stream, store |
| FLOPS_SP | sum |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |
| BRANCH | load, triad, copy, stream, store |
| FLOPS_DP | triad, stream |
| DATA | triad, copy, stream, store |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 243507kB, 447078kB, 650649kB, 854220kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 243507kB and so on.



![westmereEX_MEM_load](./images/accuracy/westmereEX/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 243507kB | 3540.00 | 3556.22 | 0.46% | 3619.00 | 3634.95 | -1.73% | 3568.50 | 3585.20 | 0.47% |
| 447078kB | 3513.00 | 3528.31 | 0.44% | 3579.00 | 3594.48 | -1.42% | 3549.20 | 3565.17 | 0.45% |
| 650649kB | 3538.00 | 3552.66 | 0.41% | 3589.00 | 3604.70 | -1.01% | 3566.20 | 3581.64 | 0.43% |
| 854220kB | 3539.00 | 3553.70 | 0.42% | 3574.00 | 3589.34 | -0.57% | 3555.90 | 3571.01 | 0.42% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 243507kB, 447078kB, 650649kB, 854220kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 243507kB and so on.



![westmereEX_MEM_triad](./images/accuracy/westmereEX/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 243507kB | 6117.50 | 6138.68 | 0.35% | 6165.00 | 6187.31 | -0.43% | 6145.50 | 6167.17 | 0.35% |
| 447078kB | 6231.25 | 6256.97 | 0.41% | 6310.00 | 6332.20 | -0.84% | 6274.25 | 6296.81 | 0.36% |
| 650649kB | 6271.25 | 6292.54 | 0.34% | 6347.50 | 6369.30 | -0.87% | 6307.25 | 6328.99 | 0.34% |
| 854220kB | 6261.25 | 6282.40 | 0.34% | 6311.25 | 6332.60 | -0.46% | 6283.75 | 6305.05 | 0.34% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 243507kB, 447078kB, 650649kB, 854220kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 243507kB and so on.



![westmereEX_MEM_copy](./images/accuracy/westmereEX/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 243507kB | 8256.00 | 8281.28 | 0.31% | 8353.50 | 8379.74 | -0.86% | 8291.55 | 8317.24 | 0.31% |
| 447078kB | 8284.50 | 8309.10 | 0.30% | 8356.50 | 8381.28 | -0.57% | 8326.35 | 8351.67 | 0.30% |
| 650649kB | 8302.50 | 8326.95 | 0.29% | 8358.00 | 8382.16 | -0.37% | 8333.10 | 8357.28 | 0.29% |
| 854220kB | 8290.50 | 8313.39 | 0.28% | 8350.50 | 8374.04 | -0.44% | 8327.40 | 8351.03 | 0.28% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 243507kB, 447078kB, 650649kB, 854220kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 243507kB and so on.



![westmereEX_MEM_stream](./images/accuracy/westmereEX/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 243507kB | 7773.14 | 7797.82 | 0.32% | 7811.80 | 7839.84 | -0.18% | 7796.21 | 7821.78 | 0.33% |
| 447078kB | 7794.47 | 7819.26 | 0.32% | 7842.47 | 7868.03 | -0.30% | 7819.00 | 7844.79 | 0.33% |
| 650649kB | 7783.81 | 7808.46 | 0.32% | 7813.14 | 7837.55 | -0.06% | 7800.34 | 7824.97 | 0.32% |
| 854220kB | 7742.47 | 7769.31 | 0.35% | 7797.14 | 7820.89 | -0.36% | 7783.27 | 7807.61 | 0.31% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 243507kB, 447078kB, 650649kB, 854220kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 243507kB and so on.



![westmereEX_MEM_store](./images/accuracy/westmereEX/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 243507kB | 9378.00 | 9401.03 | 0.25% | 9550.00 | 9573.38 | -1.56% | 9465.40 | 9488.64 | 0.25% |
| 447078kB | 9454.00 | 9477.48 | 0.25% | 9632.00 | 9655.09 | -1.60% | 9531.80 | 9555.34 | 0.25% |
| 650649kB | 9478.00 | 9499.16 | 0.22% | 9594.00 | 9616.31 | -0.99% | 9548.00 | 9570.04 | 0.23% |
| 854220kB | 9456.00 | 9476.77 | 0.22% | 9590.00 | 9610.83 | -1.18% | 9545.00 | 9566.34 | 0.22% |


### Verification of Group FLOPS_SP

#### Verification of Group FLOPS_SP with Test sum


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![westmereEX_FLOPS_SP_sum](./images/accuracy/westmereEX/FLOPS_SP_sum.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 9387.00 | 9394.01 | 0.07% | 9397.00 | 9403.34 | -0.03% | 9393.80 | 9400.19 | 0.07% |
| 128kB | 5517.00 | 5521.90 | 0.09% | 5605.00 | 5607.71 | -1.48% | 5581.60 | 5584.96 | 0.06% |
| 2MB | 3918.00 | 3978.05 | 1.53% | 4035.00 | 4082.58 | -1.41% | 3978.50 | 4032.26 | 1.35% |
| 1GB | 1371.00 | 1523.73 | 11.14% | 1376.00 | 1543.29 | 10.74% | 1372.90 | 1536.30 | 11.90% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmereEX_L2_load](./images/accuracy/westmereEX/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 12673.00 | 12763.99 | 0.72% | 12683.00 | 12773.88 | 0.64% | 12675.80 | 12766.42 | 0.71% |
| 129kB | 12621.00 | 12685.28 | 0.51% | 12676.00 | 12740.17 | 0.07% | 12659.20 | 12723.42 | 0.51% |
| 173kB | 10198.00 | 10236.16 | 0.37% | 12681.00 | 12728.09 | -19.28% | 12116.80 | 12162.03 | 0.37% |
| 217kB | 10427.00 | 10460.19 | 0.32% | 12660.00 | 12699.52 | -17.38% | 11373.60 | 11409.62 | 0.32% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmereEX_L2_triad](./images/accuracy/westmereEX/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 25990.00 | 26185.96 | 0.75% | 26380.00 | 26579.56 | -0.74% | 26200.00 | 26397.06 | 0.75% |
| 129kB | 25306.25 | 25467.46 | 0.64% | 26386.25 | 26545.84 | -3.48% | 26001.50 | 26160.72 | 0.61% |
| 173kB | 25442.50 | 25564.00 | 0.48% | 26320.00 | 26441.41 | -2.87% | 25963.50 | 26084.42 | 0.47% |
| 217kB | 24948.75 | 25050.79 | 0.41% | 26307.50 | 26407.16 | -4.78% | 25370.50 | 25472.68 | 0.40% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmereEX_L2_copy](./images/accuracy/westmereEX/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 30363.00 | 30508.59 | 0.48% | 30439.50 | 30585.56 | 0.23% | 30412.50 | 30558.10 | 0.48% |
| 129kB | 30088.50 | 30210.86 | 0.41% | 30583.50 | 30712.60 | -1.22% | 30437.40 | 30564.67 | 0.42% |
| 173kB | 28635.00 | 28715.81 | 0.28% | 30415.50 | 30500.75 | -5.59% | 29709.00 | 29792.26 | 0.28% |
| 217kB | 27922.50 | 27978.16 | 0.20% | 28855.50 | 28912.53 | -3.04% | 28591.20 | 28648.16 | 0.20% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmereEX_L2_stream](./images/accuracy/westmereEX/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 34811.13 | 35023.00 | 0.61% | 34996.46 | 35199.69 | 0.08% | 34911.66 | 35117.90 | 0.59% |
| 129kB | 34607.13 | 34773.92 | 0.48% | 34935.13 | 35074.08 | -0.46% | 34843.40 | 34987.54 | 0.41% |
| 173kB | 33195.17 | 33298.48 | 0.31% | 34884.46 | 34992.51 | -4.55% | 34112.48 | 34228.84 | 0.34% |
| 217kB | 31785.87 | 31883.87 | 0.31% | 33763.16 | 33861.67 | -5.57% | 32927.98 | 33025.32 | 0.30% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmereEX_L2_store](./images/accuracy/westmereEX/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 33828.00 | 33962.73 | 0.40% | 33844.00 | 33979.96 | 0.35% | 33834.80 | 33970.55 | 0.40% |
| 129kB | 33874.00 | 33973.86 | 0.29% | 33910.00 | 34009.11 | 0.19% | 33896.40 | 33995.76 | 0.29% |
| 173kB | 31634.00 | 31697.30 | 0.20% | 33930.00 | 33998.77 | -6.58% | 32839.60 | 32906.37 | 0.20% |
| 217kB | 31754.00 | 31811.21 | 0.18% | 33488.00 | 33547.27 | -5.01% | 32391.20 | 32448.88 | 0.18% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 6424kB, 12516kB, 18608kB, 24700kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 6424kB and so on.



![westmereEX_L3_load](./images/accuracy/westmereEX/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 6424kB | 8633.00 | 8657.52 | 0.28% | 10429.00 | 10472.19 | -16.99% | 9728.60 | 9764.05 | 0.36% |
| 12516kB | 8698.00 | 8721.64 | 0.27% | 10439.00 | 10478.43 | -16.45% | 9599.60 | 9631.54 | 0.33% |
| 18608kB | 8975.00 | 9003.13 | 0.31% | 9308.00 | 9339.58 | -3.28% | 9104.60 | 9134.12 | 0.32% |
| 24700kB | 6455.00 | 6475.90 | 0.32% | 6573.00 | 6595.44 | -1.48% | 6529.60 | 6551.01 | 0.33% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 6424kB, 12516kB, 18608kB, 24700kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 6424kB and so on.



![westmereEX_L3_triad](./images/accuracy/westmereEX/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 6424kB | 21534.62 | 18111.34 | -15.90% | 21553.28 | 18161.49 | -15.97% | 21541.01 | 18138.70 | -15.79% |
| 12516kB | 21522.62 | 18163.14 | -15.61% | 21537.28 | 18212.34 | -15.67% | 21530.88 | 18191.98 | -15.51% |
| 18608kB | 20466.88 | 16993.78 | -16.97% | 20654.83 | 17217.70 | -17.72% | 20588.19 | 17136.45 | -16.77% |
| 24700kB | 15334.83 | 12126.39 | -20.92% | 15585.44 | 12338.78 | -22.19% | 15463.33 | 12234.72 | -20.88% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 6424kB, 12516kB, 18608kB, 24700kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 6424kB and so on.



![westmereEX_L3_copy](./images/accuracy/westmereEX/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 6424kB | 21337.50 | 20227.52 | -5.20% | 22005.00 | 21445.81 | -8.08% | 21866.10 | 21194.89 | -3.07% |
| 12516kB | 22023.00 | 21471.73 | -2.50% | 22032.00 | 21494.06 | -2.54% | 22027.80 | 21481.95 | -2.48% |
| 18608kB | 20823.00 | 20014.97 | -3.88% | 21055.50 | 20271.46 | -4.94% | 20889.90 | 20091.20 | -3.82% |
| 24700kB | 15124.50 | 13238.64 | -12.47% | 15264.00 | 13415.72 | -13.27% | 15193.50 | 13329.78 | -12.27% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 6424kB, 12516kB, 18608kB, 24700kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 6424kB and so on.



![westmereEX_L3_stream](./images/accuracy/westmereEX/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 6424kB | 23099.56 | 22974.45 | -0.54% | 23120.88 | 23002.75 | -0.63% | 23114.75 | 22992.30 | -0.53% |
| 12516kB | 23066.23 | 22958.19 | -0.47% | 23110.22 | 23002.80 | -0.66% | 23093.69 | 22986.67 | -0.46% |
| 18608kB | 21814.54 | 21460.69 | -1.62% | 21949.18 | 21629.09 | -2.23% | 21881.19 | 21539.48 | -1.56% |
| 24700kB | 16494.54 | 14862.71 | -9.89% | 16611.85 | 15000.47 | -10.53% | 16543.06 | 14921.98 | -9.80% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 6424kB, 12516kB, 18608kB, 24700kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 6424kB and so on.



![westmereEX_L3_store](./images/accuracy/westmereEX/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 6424kB | 26976.00 | 26828.84 | -0.55% | 26988.00 | 26849.52 | -0.59% | 26980.80 | 26838.20 | -0.53% |
| 12516kB | 26666.00 | 26408.34 | -0.97% | 26978.00 | 26843.31 | -2.11% | 26914.40 | 26751.51 | -0.61% |
| 18608kB | 24670.00 | 24468.43 | -0.82% | 25312.00 | 25156.82 | -3.33% | 24997.60 | 24826.13 | -0.69% |
| 24700kB | 16680.00 | 15749.95 | -5.58% | 16968.00 | 16092.17 | -7.18% | 16845.20 | 15946.85 | -5.33% |


### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_BRANCH_load](./images/accuracy/westmereEX/BRANCH_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 8.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% | 8.00 | 7.01 | -12.40% |
| 1MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 4MB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |
| 1GB | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% | 8.00 | 7.00 | -12.50% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_BRANCH_triad](./images/accuracy/westmereEX/BRANCH_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 19.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_BRANCH_copy](./images/accuracy/westmereEX/BRANCH_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 11.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% |
| 1MB | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_BRANCH_stream](./images/accuracy/westmereEX/BRANCH_stream.jpg)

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



![westmereEX_BRANCH_store](./images/accuracy/westmereEX/BRANCH_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 7.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% |
| 1MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


### Verification of Group FLOPS_DP

#### Verification of Group FLOPS_DP with Test triad


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![westmereEX_FLOPS_DP_triad](./images/accuracy/westmereEX/FLOPS_DP_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1553.00 | 1554.42 | 0.09% | 1554.00 | 1556.04 | 0.03% | 1553.50 | 1555.19 | 0.11% |
| 24kB | 1560.00 | 1561.32 | 0.08% | 1562.00 | 1563.07 | -0.04% | 1560.90 | 1562.14 | 0.08% |
| 128kB | 1260.00 | 1261.04 | 0.08% | 1314.00 | 1315.16 | -4.03% | 1297.30 | 1298.22 | 0.07% |
| 2MB | 1030.00 | 1030.23 | 0.02% | 1033.00 | 1033.46 | -0.27% | 1030.70 | 1031.33 | 0.06% |
| 1GB | 313.00 | 314.00 | 0.32% | 316.00 | 318.09 | -0.63% | 314.10 | 315.37 | 0.41% |


#### Verification of Group FLOPS_DP with Test stream


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![westmereEX_FLOPS_DP_stream](./images/accuracy/westmereEX/FLOPS_DP_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 4611.00 | 4618.43 | 0.16% | 4618.00 | 4625.44 | 0.01% | 4616.10 | 4623.45 | 0.16% |
| 24kB | 4384.00 | 4394.80 | 0.25% | 4635.00 | 4639.65 | -5.18% | 4608.90 | 4613.95 | 0.11% |
| 128kB | 2115.00 | 2280.95 | 7.85% | 2187.00 | 2372.88 | 4.30% | 2170.40 | 2351.70 | 8.35% |
| 2MB | 1449.00 | 1651.79 | 14.00% | 1452.00 | 1656.84 | 13.76% | 1450.80 | 1654.83 | 14.06% |
| 1GB | 488.00 | 589.40 | 20.78% | 490.00 | 591.86 | 20.29% | 488.60 | 590.40 | 20.83% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_DATA_triad](./images/accuracy/westmereEX/DATA_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 3.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_DATA_copy](./images/accuracy/westmereEX/DATA_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmereEX_DATA_stream](./images/accuracy/westmereEX/DATA_stream.jpg)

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



![westmereEX_DATA_store](./images/accuracy/westmereEX/DATA_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 0.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.01 | 0.00% | 0.00 | 0.01 | 0.00% | 0.00 | 0.01 | 0.00% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
