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
| FLOPS_AVX | triad_avx |
| MEM | load, triad, copy, stream, store |
| FLOPS_SP | sum |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |
| FLOPS_DP | triad, stream |
| BRANCH | load, triad, copy, stream, store |
| DATA | triad, copy, stream, store |

For each varification group, the tests are performed twice. Once in a plain manner without measuring but calculating and scaling the resulting values and once through an instumented code with LIKWID.<br>


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group FLOPS_AVX

#### Verification of Group FLOPS_AVX with Test triad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_FLOPS_AVX_triad_avx](./images/accuracy/sandybridgeEP/FLOPS_AVX_triad_avx.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 0.00 | 7864.65 | 0.00% | 0.00 | 7871.73 | 0.00% | 0.00 | 7866.98 | 0.00% |
| 128kB | 0.00 | 3396.72 | 0.00% | 0.00 | 3491.36 | 0.00% | 0.00 | 3440.07 | 0.00% |
| 2MB | 0.00 | 2602.16 | 0.00% | 0.00 | 2610.18 | 0.00% | 0.00 | 2606.14 | 0.00% |
| 1GB | 0.00 | 1833.26 | 0.00% | 0.00 | 1843.49 | 0.00% | 0.00 | 1838.45 | 0.00% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_MEM_load](./images/accuracy/sandybridgeEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 71678.00 | 13.88 | -99.98% | 72711.00 | 14.34 | -99.98% | 72364.90 | 14.11 | -99.98% |
| 128kB | 43166.00 | 14.03 | -99.97% | 44387.00 | 15.15 | -99.97% | 43731.70 | 14.29 | -99.97% |
| 2MB | 26746.00 | 13.89 | -99.95% | 26764.00 | 14.11 | -99.95% | 26758.50 | 14.01 | -99.95% |
| 1GB | 13392.00 | 13426.51 | 0.26% | 13408.00 | 13444.32 | 0.14% | 13402.40 | 13437.89 | 0.26% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_MEM_triad](./images/accuracy/sandybridgeEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 116905.00 | 13.88 | -99.99% | 117616.25 | 15.51 | -99.99% | 117153.12 | 14.15 | -99.99% |
| 128kB | 59115.00 | 13.94 | -99.98% | 60322.50 | 15.01 | -99.98% | 59727.62 | 14.21 | -99.98% |
| 2MB | 36055.00 | 13.88 | -99.96% | 36112.50 | 16.60 | -99.96% | 36077.12 | 14.22 | -99.96% |
| 1GB | 17456.25 | 17481.22 | 0.14% | 17482.50 | 17507.33 | -0.01% | 17474.25 | 17499.61 | 0.15% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_MEM_copy](./images/accuracy/sandybridgeEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 143041.50 | 13.90 | -99.99% | 143128.50 | 14.35 | -99.99% | 143091.30 | 14.13 | -99.99% |
| 128kB | 68209.50 | 13.98 | -99.98% | 71079.00 | 17.06 | -99.98% | 69818.85 | 14.42 | -99.98% |
| 2MB | 39789.00 | 13.96 | -99.96% | 39829.50 | 15.02 | -99.96% | 39814.50 | 14.19 | -99.96% |
| 1GB | 19341.00 | 19369.80 | 0.15% | 19371.00 | 19399.88 | -0.01% | 19355.10 | 19384.13 | 0.15% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 12kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![sandybridgeEP_MEM_stream](./images/accuracy/sandybridgeEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 105030.10 | 13.87 | -99.99% | 105232.26 | 14.35 | -99.99% | 105125.19 | 14.01 | -99.99% |
| 128kB | 67263.42 | 13.88 | -99.98% | 68272.89 | 14.09 | -99.98% | 67689.95 | 13.93 | -99.98% |
| 2MB | 37756.04 | 13.90 | -99.96% | 37835.84 | 16.67 | -99.96% | 37804.98 | 14.23 | -99.96% |
| 1GB | 17857.91 | 17930.31 | 0.41% | 17936.38 | 18011.80 | -0.03% | 17903.00 | 17976.55 | 0.41% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_MEM_store](./images/accuracy/sandybridgeEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 96866.00 | 13.89 | -99.99% | 97056.00 | 17.33 | -99.99% | 96990.20 | 14.47 | -99.99% |
| 128kB | 58214.00 | 13.87 | -99.98% | 59196.00 | 14.95 | -99.98% | 58649.60 | 14.14 | -99.98% |
| 2MB | 42336.00 | 14.00 | -99.97% | 42386.00 | 15.05 | -99.97% | 42366.80 | 14.35 | -99.97% |
| 1GB | 20354.00 | 20395.45 | 0.20% | 20420.00 | 20458.45 | -0.12% | 20394.80 | 20433.63 | 0.19% |


### Verification of Group FLOPS_SP

#### Verification of Group FLOPS_SP with Test sum


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![sandybridgeEP_FLOPS_SP_sum](./images/accuracy/sandybridgeEP/FLOPS_SP_sum.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 0.00 | 12176.15 | 0.00% | 0.00 | 12181.75 | 0.00% | 0.00 | 12179.43 | 0.00% |
| 128kB | 0.00 | 10012.48 | 0.00% | 0.00 | 10041.65 | 0.00% | 0.00 | 10024.07 | 0.00% |
| 2MB | 0.00 | 7259.54 | 0.00% | 0.00 | 7273.77 | 0.00% | 0.00 | 7269.05 | 0.00% |
| 1GB | 0.00 | 3382.53 | 0.00% | 0.00 | 3384.82 | 0.00% | 0.00 | 3383.49 | 0.00% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L2_load](./images/accuracy/sandybridgeEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 68715.00 | 0.10 | -100.00% | 69430.00 | 0.15 | -100.00% | 69015.00 | 0.13 | -100.00% |
| 1MB | 26745.00 | 26771.87 | 0.10% | 26758.00 | 26784.25 | 0.05% | 26752.40 | 26779.09 | 0.10% |
| 4MB | 26769.00 | 26779.98 | 0.04% | 26861.00 | 26925.14 | -0.30% | 26805.60 | 26838.28 | 0.12% |
| 1GB | 13407.00 | 13411.97 | 0.04% | 13413.00 | 13418.22 | -0.01% | 13409.60 | 13414.56 | 0.04% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L2_triad](./images/accuracy/sandybridgeEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 114382.50 | 0.19 | -100.00% | 114590.00 | 0.40 | -100.00% | 114536.00 | 0.25 | -100.00% |
| 1MB | 36087.50 | 36209.96 | 0.34% | 36121.25 | 36242.98 | 0.25% | 36102.50 | 36224.62 | 0.34% |
| 4MB | 35700.00 | 35864.94 | 0.46% | 35765.00 | 35928.61 | 0.28% | 35729.75 | 35894.42 | 0.46% |
| 1GB | 17450.00 | 17469.08 | 0.11% | 17468.75 | 17488.07 | 0.00% | 17456.00 | 17475.53 | 0.11% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L2_copy](./images/accuracy/sandybridgeEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 137895.00 | 0.17 | -100.00% | 138349.50 | 0.94 | -100.00% | 138222.60 | 0.35 | -100.00% |
| 1MB | 39816.00 | 39837.64 | 0.05% | 39841.50 | 39862.78 | -0.01% | 39828.60 | 39850.27 | 0.05% |
| 4MB | 39528.00 | 39590.25 | 0.16% | 39601.50 | 39663.66 | -0.03% | 39568.80 | 39631.26 | 0.16% |
| 1GB | 19311.00 | 19315.87 | 0.03% | 19324.50 | 19329.02 | -0.04% | 19317.90 | 19322.76 | 0.03% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L2_stream](./images/accuracy/sandybridgeEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 105112.56 | 0.13 | -100.00% | 105236.25 | 0.18 | -100.00% | 105166.56 | 0.16 | -100.00% |
| 1MB | 37870.42 | 38014.91 | 0.38% | 37914.31 | 38058.76 | 0.27% | 37897.29 | 38041.56 | 0.38% |
| 4MB | 37525.95 | 37711.41 | 0.49% | 37617.72 | 37803.08 | 0.25% | 37579.95 | 37765.49 | 0.49% |
| 1GB | 17936.38 | 17991.02 | 0.30% | 17953.67 | 18008.38 | 0.21% | 17945.16 | 18000.04 | 0.31% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L2_store](./images/accuracy/sandybridgeEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 96040.00 | 0.11 | -100.00% | 96078.00 | 0.13 | -100.00% | 96056.40 | 0.12 | -100.00% |
| 1MB | 42332.00 | 42348.69 | 0.04% | 42414.00 | 42431.15 | -0.15% | 42392.00 | 42409.45 | 0.04% |
| 4MB | 42440.00 | 42453.12 | 0.03% | 42460.00 | 42470.23 | -0.02% | 42448.40 | 42459.90 | 0.03% |
| 1GB | 20410.00 | 20413.92 | 0.02% | 20424.00 | 20429.29 | -0.05% | 20416.00 | 20420.79 | 0.02% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L3_load](./images/accuracy/sandybridgeEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 68504.00 | 0.05 | -100.00% | 69615.00 | 0.09 | -100.00% | 69059.80 | 0.06 | -100.00% |
| 1MB | 26747.00 | 21851.59 | -18.30% | 26756.00 | 21857.13 | -18.33% | 26751.80 | 21854.55 | -18.31% |
| 4MB | 26760.00 | 21819.69 | -18.46% | 26858.00 | 21881.12 | -18.76% | 26783.60 | 21867.82 | -18.35% |
| 1GB | 13402.00 | 11317.68 | -15.55% | 13412.00 | 11326.00 | -15.62% | 13408.20 | 11322.94 | -15.55% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L3_triad](./images/accuracy/sandybridgeEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 122078.81 | 0.07 | -100.00% | 122210.77 | 0.12 | -100.00% | 122163.32 | 0.08 | -100.00% |
| 1MB | 38439.72 | 32549.76 | -15.32% | 38491.71 | 32595.98 | -15.44% | 38469.31 | 32577.92 | -15.31% |
| 4MB | 38082.48 | 32167.61 | -15.53% | 38123.80 | 32208.07 | -15.62% | 38107.27 | 32185.71 | -15.54% |
| 1GB | 18556.69 | 16470.00 | -11.24% | 18588.69 | 16520.84 | -11.40% | 18573.49 | 16498.25 | -11.17% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L3_copy](./images/accuracy/sandybridgeEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 138271.50 | 0.04 | -100.00% | 138327.00 | 0.11 | -100.00% | 138299.70 | 0.06 | -100.00% |
| 1MB | 39805.50 | 34882.65 | -12.37% | 39840.00 | 34928.32 | -12.44% | 39825.90 | 34907.16 | -12.35% |
| 4MB | 1.50 | 34698.64 | 2313142.67% | 39639.00 | 34740.24 | -12.46% | 31683.30 | 34717.75 | 9.58% |
| 1GB | 18762.00 | 16928.23 | -9.77% | 19323.00 | 17425.30 | -12.39% | 19199.70 | 17317.38 | -9.80% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L3_stream](./images/accuracy/sandybridgeEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 105067.34 | 0.07 | -100.00% | 105201.67 | 0.10 | -100.00% | 105108.57 | 0.08 | -100.00% |
| 1MB | 37881.06 | 34509.49 | -8.90% | 37924.95 | 34555.67 | -9.01% | 37900.48 | 34530.73 | -8.89% |
| 4MB | 37516.64 | 34152.30 | -8.97% | 37597.77 | 34258.95 | -9.16% | 37551.75 | 34204.63 | -8.91% |
| 1GB | 17836.63 | 16645.18 | -6.68% | 17908.45 | 16662.67 | -7.05% | 17891.16 | 16653.84 | -6.92% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_L3_store](./images/accuracy/sandybridgeEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 96038.00 | 0.03 | -100.00% | 96070.00 | 0.07 | -100.00% | 96062.00 | 0.05 | -100.00% |
| 1MB | 42400.00 | 33501.43 | -20.99% | 42440.00 | 33525.78 | -21.06% | 42411.60 | 33512.03 | -20.98% |
| 4MB | 42436.00 | 33275.37 | -21.59% | 42464.00 | 33292.12 | -21.64% | 42448.00 | 33281.56 | -21.59% |
| 1GB | 20356.00 | 17380.64 | -14.62% | 20376.00 | 17400.43 | -14.70% | 20362.80 | 17387.88 | -14.61% |


### Verification of Group FLOPS_DP

#### Verification of Group FLOPS_DP with Test triad


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![sandybridgeEP_FLOPS_DP_triad](./images/accuracy/sandybridgeEP/FLOPS_DP_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 5718.74 | 0.00% | 0.00 | 5731.05 | 0.00% | 0.00 | 5728.29 | 0.00% |
| 24kB | 0.00 | 5947.46 | 0.00% | 0.00 | 5951.62 | 0.00% | 0.00 | 5949.61 | 0.00% |
| 128kB | 0.00 | 3902.27 | 0.00% | 0.00 | 4068.34 | 0.00% | 0.00 | 3991.84 | 0.00% |
| 2MB | 0.00 | 2050.82 | 0.00% | 0.00 | 2054.50 | 0.00% | 0.00 | 2052.60 | 0.00% |
| 1GB | 0.00 | 1179.75 | 0.00% | 0.00 | 1186.79 | 0.00% | 0.00 | 1182.95 | 0.00% |


#### Verification of Group FLOPS_DP with Test stream


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![sandybridgeEP_FLOPS_DP_stream](./images/accuracy/sandybridgeEP/FLOPS_DP_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MFLOP/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 6583.41 | 0.00% | 0.00 | 6594.29 | 0.00% | 0.00 | 6588.16 | 0.00% |
| 24kB | 0.00 | 6807.03 | 0.00% | 0.00 | 6825.48 | 0.00% | 0.00 | 6819.49 | 0.00% |
| 128kB | 0.00 | 5350.36 | 0.00% | 0.00 | 5458.47 | 0.00% | 0.00 | 5407.25 | 0.00% |
| 2MB | 0.00 | 3993.82 | 0.00% | 0.00 | 3999.71 | 0.00% | 0.00 | 3996.19 | 0.00% |
| 1GB | 0.00 | 2185.84 | 0.00% | 0.00 | 2200.23 | 0.00% | 0.00 | 2190.92 | 0.00% |


### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_BRANCH_load](./images/accuracy/sandybridgeEP/BRANCH_load.jpg)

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



![sandybridgeEP_BRANCH_triad](./images/accuracy/sandybridgeEP/BRANCH_triad.jpg)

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



![sandybridgeEP_BRANCH_copy](./images/accuracy/sandybridgeEP/BRANCH_copy.jpg)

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



![sandybridgeEP_BRANCH_stream](./images/accuracy/sandybridgeEP/BRANCH_stream.jpg)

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



![sandybridgeEP_BRANCH_store](./images/accuracy/sandybridgeEP/BRANCH_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 7.00. The table entries for BENCH and LIKWID have the unit 'Instructions per branch'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.04 | 0.53% | 7.00 | 7.04 | 0.53% | 7.00 | 7.04 | 0.53% |
| 1MB | 7.00 | 7.00 | 0.01% | 7.00 | 7.00 | 0.01% | 7.00 | 7.00 | 0.01% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_DATA_triad](./images/accuracy/sandybridgeEP/DATA_triad.jpg)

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



![sandybridgeEP_DATA_copy](./images/accuracy/sandybridgeEP/DATA_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 1.06% | 1.00 | 1.01 | 1.06% | 1.00 | 1.01 | 1.06% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.02% |
| 4MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.01% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![sandybridgeEP_DATA_stream](./images/accuracy/sandybridgeEP/DATA_stream.jpg)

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



![sandybridgeEP_DATA_store](./images/accuracy/sandybridgeEP/DATA_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 0.00. The table entries for BENCH and LIKWID have the unit 'Load/Store ratio'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.02 | 0.00% | 0.00 | 0.02 | 0.00% | 0.00 | 0.02 | 0.00% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
