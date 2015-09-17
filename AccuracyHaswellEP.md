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
| INST_RETIRED_ANY | load, daxpy, stream, ddot, triad, copy, store |
| DATA | triad, copy, stream, store |
| FLOPS_AVX | triad_avx, stream_avx, daxpy_avx, ddot_avx |
| HA | load, copy, stream, ddot, triad, daxpy, store |
| L2 | load, copy, stream, ddot, triad, daxpy, store |
| L3 | load, copy, stream, ddot, triad, daxpy, store |
| MEM | load, copy, stream, ddot, triad, daxpy, store |
| UOPS_RETIRED_ANY | triad, daxpy, ddot, stream |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_load](./images/accuracy/haswellEP/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.95 | 0.43% | 11.00 | 10.95 | 0.43% | 11.00 | 10.95 | 0.43% |
| 1MB | 11.00 | 11.00 | 0.01% | 11.00 | 11.00 | 0.01% | 11.00 | 11.00 | 0.01% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_triad](./images/accuracy/haswellEP/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | 1.65% | 19.00 | 18.69 | 1.65% | 19.00 | 18.69 | 1.65% |
| 1MB | 19.00 | 19.00 | 0.02% | 19.00 | 19.00 | 0.02% | 19.00 | 19.00 | 0.02% |
| 4MB | 19.00 | 19.00 | 0.01% | 19.00 | 19.00 | 0.01% | 19.00 | 19.00 | 0.01% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_copy](./images/accuracy/haswellEP/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | 0.38% | 11.00 | 10.96 | 0.38% | 11.00 | 10.96 | 0.38% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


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


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_BRANCH_stream](./images/accuracy/haswellEP/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.77 | 1.19% | 19.00 | 18.77 | 1.19% | 19.00 | 18.77 | 1.19% |
| 1MB | 19.00 | 19.00 | 0.01% | 19.00 | 19.00 | 0.02% | 19.00 | 19.00 | 0.02% |
| 4MB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


### Verification of Group INST_RETIRED_ANY

#### Verification of Group INST_RETIRED_ANY with Test load


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_load](./images/accuracy/haswellEP/INST_RETIRED_ANY_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 2084798688.00 | 2084804000.00 | 0.00% | 2084798688.00 | 2084804000.00 | 0.00% | 2084798688.00 | 2084804000.00 | 0.00% |
| 435096kB | 2093899516.00 | 2093905000.00 | 0.00% | 2093899516.00 | 2093905000.00 | 0.00% | 2093899516.00 | 2093905000.00 | 0.00% |
| 641329kB | 2094339901.00 | 2094345000.00 | 0.00% | 2094339901.00 | 2094345000.00 | 0.00% | 2094339901.00 | 2094345000.00 | 0.00% |
| 847562kB | 2039446040.00 | 2039451000.00 | 0.00% | 2039446040.00 | 2039451000.00 | 0.00% | 2039446040.00 | 2039451000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test daxpy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_daxpy](./images/accuracy/haswellEP/INST_RETIRED_ANY_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 3329241121.00 | 3329247000.00 | 0.00% | 3329241121.00 | 3329247000.00 | 0.00% | 3329241121.00 | 3329247000.00 | 0.00% |
| 435096kB | 3358397267.00 | 3358402000.00 | 0.00% | 3358397267.00 | 3358402000.00 | 0.00% | 3358397267.00 | 3358402000.00 | 0.00% |
| 641329kB | 3236707112.00 | 3236712000.00 | 0.00% | 3236707112.00 | 3236712000.00 | 0.00% | 3236707112.00 | 3236712000.00 | 0.00% |
| 847562kB | 3271059549.00 | 3271064000.00 | 0.00% | 3271059549.00 | 3271064000.00 | 0.00% | 3271059549.00 | 3271064000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_stream](./images/accuracy/haswellEP/INST_RETIRED_ANY_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 2400676940.00 | 2400683000.00 | 0.00% | 2445972731.00 | 2445979000.00 | 0.00% | 2409736098.20 | 2409742200.00 | 0.00% |
| 435096kB | 2411157017.00 | 2411162000.00 | 0.00% | 2411157017.00 | 2411162000.00 | 0.00% | 2411157017.00 | 2411162000.00 | 0.00% |
| 641329kB | 2411664127.00 | 2411669000.00 | 0.00% | 2411664127.00 | 2411669000.00 | 0.00% | 2411664127.00 | 2411669000.00 | 0.00% |
| 847562kB | 2348452837.00 | 2348458000.00 | 0.00% | 2348452837.00 | 2348458000.00 | 0.00% | 2348452837.00 | 2348458000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test ddot


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_ddot](./images/accuracy/haswellEP/INST_RETIRED_ANY_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 2574708497.00 | 2574714000.00 | 0.00% | 2574708497.00 | 2574714000.00 | 0.00% | 2574708497.00 | 2574714000.00 | 0.00% |
| 435096kB | 2549390642.00 | 2549396000.00 | 0.00% | 2549390642.00 | 2549396000.00 | 0.00% | 2549390642.00 | 2549396000.00 | 0.00% |
| 641329kB | 2555295092.00 | 2555300000.00 | 0.00% | 2555295092.00 | 2555300000.00 | 0.00% | 2555295092.00 | 2555300000.00 | 0.00% |
| 847562kB | 2582415437.00 | 2582420000.00 | 0.00% | 2582415437.00 | 2582420000.00 | 0.00% | 2582415437.00 | 2582420000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_triad](./images/accuracy/haswellEP/INST_RETIRED_ANY_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 1834479808.00 | 1834486000.00 | 0.00% | 1868451656.00 | 1868458000.00 | 0.00% | 1854862916.80 | 1854869200.00 | 0.00% |
| 435096kB | 1872952053.00 | 1872957000.00 | 0.00% | 1872952053.00 | 1872957000.00 | 0.00% | 1872952053.00 | 1872957000.00 | 0.00% |
| 641329kB | 1808747918.00 | 1808753000.00 | 0.00% | 1808747918.00 | 1808753000.00 | 0.00% | 1808747918.00 | 1808753000.00 | 0.00% |
| 847562kB | 1761339764.00 | 1761345000.00 | 0.00% | 1761339764.00 | 1761345000.00 | 0.00% | 1761339764.00 | 1761345000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test copy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_copy](./images/accuracy/haswellEP/INST_RETIRED_ANY_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 1888119568.00 | 1888125000.00 | 0.00% | 1888119568.00 | 1888125000.00 | 0.00% | 1888119568.00 | 1888125000.00 | 0.00% |
| 435096kB | 1869553141.00 | 1869558000.00 | 0.00% | 1869553141.00 | 1869558000.00 | 0.00% | 1869553141.00 | 1869558000.00 | 0.00% |
| 641329kB | 1873883071.00 | 1873888000.00 | 0.00% | 1873883071.00 | 1873888000.00 | 0.00% | 1873883071.00 | 1873888000.00 | 0.00% |
| 847562kB | 1893771324.00 | 1893776000.00 | 0.00% | 1893771324.00 | 1893776000.00 | 0.00% | 1893771324.00 | 1893776000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test store


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_INST_RETIRED_ANY_store](./images/accuracy/haswellEP/INST_RETIRED_ANY_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 1802295956.00 | 1802301000.00 | 0.00% | 1802295956.00 | 1802301000.00 | 0.00% | 1802295956.00 | 1802301000.00 | 0.00% |
| 435096kB | 1808367770.00 | 1808373000.00 | 0.00% | 1808367770.00 | 1808373000.00 | 0.00% | 1808367770.00 | 1808373000.00 | 0.00% |
| 641329kB | 1823779341.00 | 1823784000.00 | 0.00% | 1823779341.00 | 1823784000.00 | 0.00% | 1823779341.00 | 1823784000.00 | 0.00% |
| 847562kB | 1854041860.00 | 1854047000.00 | 0.00% | 1854041860.00 | 1854047000.00 | 0.00% | 1854041860.00 | 1854047000.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_DATA_triad](./images/accuracy/haswellEP/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | 0.70% | 3.00 | 2.98 | 0.70% | 3.00 | 2.98 | 0.70% |
| 1MB | 3.00 | 3.00 | 0.01% | 3.00 | 3.00 | 0.01% | 3.00 | 3.00 | 0.01% |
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
| 12kB | 2.00 | 2.00 | 0.10% | 2.00 | 2.00 | 0.10% | 2.00 | 2.00 | 0.10% |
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

#### Verification of Group FLOPS_AVX with Test triad_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_triad_avx](./images/accuracy/haswellEP/FLOPS_AVX_triad_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 7967.00 | 7969.53 | 0.03% | 7931.00 | 7934.49 | 0.04% | 7967.00 | 7970.08 | 0.04% |
| 128kB | 3048.00 | 3048.50 | 0.02% | 2608.00 | 2609.37 | 0.05% | 2934.00 | 2934.95 | 0.03% |
| 2MB | 1680.00 | 1680.27 | 0.02% | 1679.00 | 1679.99 | 0.06% | 1679.80 | 1680.40 | 0.04% |
| 1GB | 779.00 | 779.21 | 0.03% | 776.00 | 777.14 | 0.15% | 779.30 | 779.97 | 0.09% |


#### Verification of Group FLOPS_AVX with Test stream_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_stream_avx](./images/accuracy/haswellEP/FLOPS_AVX_stream_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
Cannot read file <type 'file'> from 0 to 10

Cannot read file <type 'file'> from 0 to 10

Cannot read file <type 'file'> from 0 to 10

| 24kB | 779.00 | 779.21 | 0.00% | 776.00 | 777.14 | 0.00% | 0.00 | 0.00 | 0.00% |
| 128kB | 779.00 | 779.21 | 0.00% | 776.00 | 777.14 | 0.00% | 0.00 | 0.00 | 0.00% |
| 2MB | 779.00 | 779.21 | 0.00% | 776.00 | 777.14 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 779.00 | 779.21 | 0.00% | 776.00 | 777.14 | 0.00% | 0.00 | 0.00 | 0.00% |


#### Verification of Group FLOPS_AVX with Test daxpy_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_daxpy_avx](./images/accuracy/haswellEP/FLOPS_AVX_daxpy_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 11589.00 | 11592.23 | 0.03% | 11588.00 | 11592.13 | 0.04% | 11585.30 | 11589.02 | 0.03% |
| 128kB | 4477.00 | 4477.68 | 0.02% | 4483.00 | 4484.46 | 0.03% | 4454.80 | 4455.86 | 0.02% |
| 2MB | 2847.00 | 2847.45 | 0.02% | 2847.00 | 2848.31 | 0.05% | 2836.70 | 2837.56 | 0.03% |
| 1GB | 1329.00 | 1329.37 | 0.03% | 1327.00 | 1328.26 | 0.09% | 1327.90 | 1328.81 | 0.07% |


#### Verification of Group FLOPS_AVX with Test ddot_avx


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_FLOPS_AVX_ddot_avx](./images/accuracy/haswellEP/FLOPS_AVX_ddot_avx.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 6311.00 | 6320.94 | 0.16% | 6313.00 | 6323.71 | 0.17% | 6312.70 | 6323.04 | 0.16% |
| 128kB | 6122.00 | 6124.58 | 0.04% | 6104.00 | 6107.41 | 0.06% | 6062.00 | 6065.03 | 0.05% |
| 2MB | 3817.00 | 3817.67 | 0.02% | 3707.00 | 3708.61 | 0.04% | 3804.90 | 3806.04 | 0.03% |
| 1GB | 1888.00 | 1888.46 | 0.02% | 1882.00 | 1883.32 | 0.07% | 1883.30 | 1884.25 | 0.05% |


### Verification of Group HA

#### Verification of Group HA with Test load


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_load](./images/accuracy/haswellEP/HA_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 10795.00 | 10810.12 | 0.14% | 12341.00 | 12360.65 | 0.16% | 12179.80 | 12197.79 | 0.15% |
| 435096kB | 12325.00 | 12342.89 | 0.15% | 12316.00 | 12335.86 | 0.16% | 12242.30 | 12260.63 | 0.15% |
| 641329kB | 12355.00 | 12372.06 | 0.14% | 12337.00 | 12362.82 | 0.21% | 12218.40 | 12237.28 | 0.15% |
| 847562kB | 12356.00 | 12372.69 | 0.14% | 11958.00 | 11977.13 | 0.16% | 12243.00 | 12261.18 | 0.15% |


#### Verification of Group HA with Test copy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_copy](./images/accuracy/haswellEP/HA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16879.50 | 16898.07 | 0.11% | 16716.00 | 16742.07 | 0.16% | 16764.90 | 16785.65 | 0.12% |
| 435096kB | 16729.50 | 16747.19 | 0.11% | 16713.00 | 16736.69 | 0.14% | 16704.15 | 16724.08 | 0.12% |
| 641329kB | 16677.00 | 16694.82 | 0.11% | 16660.50 | 16683.56 | 0.14% | 16687.65 | 16707.44 | 0.12% |
| 847562kB | 16627.50 | 16645.59 | 0.11% | 16641.00 | 16662.22 | 0.13% | 16647.00 | 16666.77 | 0.12% |


#### Verification of Group HA with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_stream](./images/accuracy/haswellEP/HA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16491.59 | 16509.43 | 0.11% | 16494.25 | 16515.55 | 0.13% | 16474.52 | 16493.80 | 0.12% |
| 435096kB | 16279.59 | 16294.67 | 0.09% | 16383.59 | 16408.94 | 0.15% | 16409.19 | 16428.72 | 0.12% |
| 641329kB | 16592.92 | 16610.53 | 0.11% | 16588.92 | 16610.25 | 0.13% | 16543.99 | 16563.31 | 0.12% |
| 847562kB | 16311.59 | 16329.87 | 0.11% | 16282.26 | 16304.17 | 0.13% | 16286.93 | 16306.54 | 0.12% |


#### Verification of Group HA with Test ddot


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_ddot](./images/accuracy/haswellEP/HA_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 11169.00 | 11186.55 | 0.16% | 11184.00 | 11204.55 | 0.18% | 11151.20 | 11170.15 | 0.17% |
| 435096kB | 10770.00 | 10786.71 | 0.16% | 11150.00 | 11169.93 | 0.18% | 11089.80 | 11108.09 | 0.16% |
| 641329kB | 11152.00 | 11169.56 | 0.16% | 11164.00 | 11183.89 | 0.18% | 11153.10 | 11171.92 | 0.17% |
| 847562kB | 11170.00 | 11187.13 | 0.15% | 11152.00 | 11177.26 | 0.23% | 11156.10 | 11175.18 | 0.17% |


#### Verification of Group HA with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_triad](./images/accuracy/haswellEP/HA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 15922.50 | 15939.54 | 0.11% | 15912.50 | 15933.02 | 0.13% | 15907.25 | 15925.64 | 0.12% |
| 435096kB | 15952.50 | 15968.99 | 0.10% | 15863.75 | 15882.31 | 0.12% | 15879.75 | 15897.06 | 0.11% |
| 641329kB | 15873.75 | 15888.79 | 0.09% | 15846.25 | 15864.72 | 0.12% | 15865.12 | 15882.05 | 0.11% |
| 847562kB | 15897.50 | 15913.04 | 0.10% | 15891.25 | 15910.58 | 0.12% | 15839.12 | 15856.31 | 0.11% |


#### Verification of Group HA with Test daxpy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_daxpy](./images/accuracy/haswellEP/HA_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 17168.00 | 17188.28 | 0.12% | 17184.00 | 17212.39 | 0.17% | 16895.10 | 16917.34 | 0.13% |
| 435096kB | 17057.00 | 17076.50 | 0.11% | 17040.00 | 17063.18 | 0.14% | 17080.30 | 17101.30 | 0.12% |
| 641329kB | 17124.00 | 17143.91 | 0.12% | 17109.00 | 17131.08 | 0.13% | 17105.20 | 17126.25 | 0.12% |
| 847562kB | 17015.00 | 17034.92 | 0.12% | 17013.00 | 17041.10 | 0.17% | 16867.70 | 16889.08 | 0.13% |


#### Verification of Group HA with Test store


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_HA_store](./images/accuracy/haswellEP/HA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16954.00 | 16973.43 | 0.11% | 16980.00 | 17001.93 | 0.13% | 16942.80 | 16963.35 | 0.12% |
| 435096kB | 16952.00 | 16971.09 | 0.11% | 16946.00 | 16969.53 | 0.14% | 16951.40 | 16972.28 | 0.12% |
| 641329kB | 16942.00 | 16960.12 | 0.11% | 16976.00 | 16997.21 | 0.12% | 16948.80 | 16968.86 | 0.12% |
| 847562kB | 16952.00 | 16970.37 | 0.11% | 16924.00 | 16952.74 | 0.17% | 16941.00 | 16962.40 | 0.13% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 17908.00 | 18038.25 | 0.73% | 17881.00 | 18016.69 | 0.76% | 17888.00 | 18020.05 | 0.74% |
| 129kB | 17884.00 | 17967.81 | 0.47% | 17886.00 | 17975.73 | 0.50% | 17885.60 | 17972.75 | 0.49% |
| 173kB | 17886.00 | 17949.43 | 0.35% | 17872.00 | 17942.90 | 0.40% | 17873.60 | 17940.32 | 0.37% |
| 217kB | 17850.00 | 17901.86 | 0.29% | 17887.00 | 17945.84 | 0.33% | 17886.40 | 17940.92 | 0.30% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 42694.50 | 42919.56 | 0.53% | 42555.00 | 42780.42 | 0.53% | 42586.20 | 42811.28 | 0.53% |
| 129kB | 43060.50 | 43245.44 | 0.43% | 43063.50 | 43250.46 | 0.43% | 43076.10 | 43262.16 | 0.43% |
| 173kB | 43264.50 | 43392.35 | 0.30% | 42859.50 | 42987.30 | 0.30% | 42877.50 | 43004.65 | 0.30% |
| 217kB | 40200.00 | 40285.36 | 0.21% | 41359.50 | 41450.48 | 0.22% | 41990.10 | 42081.16 | 0.22% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 38125.71 | 38757.37 | 1.66% | 38072.38 | 38706.71 | 1.67% | 38108.11 | 38741.34 | 1.66% |
| 129kB | 38119.05 | 38593.83 | 1.25% | 38231.04 | 38732.04 | 1.31% | 38201.98 | 38694.86 | 1.29% |
| 173kB | 38195.05 | 38608.70 | 1.08% | 38232.38 | 38661.95 | 1.12% | 38238.24 | 38661.90 | 1.11% |
| 217kB | 37119.07 | 37453.39 | 0.90% | 38177.71 | 38574.42 | 1.04% | 37670.26 | 38038.33 | 0.98% |


#### Verification of Group L2 with Test ddot


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_ddot](./images/accuracy/haswellEP/L2_ddot.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 12265.00 | 15747.25 | 28.39% | 12265.00 | 16751.50 | 36.58% | 12261.40 | 16309.11 | 33.01% |
| 129kB | 12243.00 | 15785.70 | 28.94% | 12262.00 | 16632.10 | 35.64% | 12257.80 | 16157.40 | 31.81% |
| 173kB | 12253.00 | 15541.05 | 26.83% | 12262.00 | 16431.80 | 34.01% | 12252.20 | 15984.21 | 30.46% |
| 217kB | 12254.00 | 14770.91 | 20.54% | 12247.00 | 15805.57 | 29.06% | 12248.60 | 15274.45 | 24.70% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 36422.50 | 37480.64 | 2.91% | 37180.00 | 38343.16 | 3.13% | 36964.75 | 38096.18 | 3.06% |
| 129kB | 35945.00 | 36770.52 | 2.30% | 37230.00 | 38344.29 | 2.99% | 36863.75 | 37897.14 | 2.80% |
| 173kB | 36033.75 | 36919.60 | 2.46% | 37321.25 | 38356.60 | 2.77% | 36913.00 | 37900.45 | 2.67% |
| 217kB | 34442.50 | 35211.15 | 2.23% | 36928.75 | 37874.62 | 2.56% | 36000.50 | 36861.99 | 2.39% |


#### Verification of Group L2 with Test daxpy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_daxpy](./images/accuracy/haswellEP/L2_daxpy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 30314.00 | 30929.54 | 2.03% | 30508.00 | 31169.59 | 2.17% | 30437.20 | 31079.79 | 2.11% |
| 129kB | 30091.00 | 30592.70 | 1.67% | 30536.00 | 31147.43 | 2.00% | 30389.20 | 30961.32 | 1.88% |
| 173kB | 29556.00 | 30026.57 | 1.59% | 30560.00 | 31132.17 | 1.87% | 30138.40 | 30666.44 | 1.75% |
| 217kB | 29852.00 | 30304.76 | 1.52% | 30592.00 | 31136.15 | 1.78% | 30365.00 | 30880.00 | 1.70% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 32566.00 | 32667.25 | 0.31% | 32570.00 | 32672.79 | 0.32% | 32564.80 | 32666.75 | 0.31% |
| 129kB | 32598.00 | 32674.11 | 0.23% | 32582.00 | 32659.33 | 0.24% | 32598.00 | 32674.75 | 0.24% |
| 173kB | 32604.00 | 32655.33 | 0.16% | 32546.00 | 32598.33 | 0.16% | 32530.00 | 32581.72 | 0.16% |
| 217kB | 32112.00 | 32157.66 | 0.14% | 32622.00 | 32669.91 | 0.15% | 31968.80 | 32014.98 | 0.14% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 17957.00 | 17971.23 | 0.08% | 17829.00 | 17844.09 | 0.08% | 17932.40 | 17947.11 | 0.08% |
| 7192kB | 18028.00 | 18035.63 | 0.04% | 17966.00 | 17974.11 | 0.05% | 18017.40 | 18025.25 | 0.04% |
| 10622kB | 18018.00 | 18025.45 | 0.04% | 18005.00 | 18013.28 | 0.05% | 18022.40 | 18030.12 | 0.04% |
| 14052kB | 18007.00 | 18013.98 | 0.04% | 18010.00 | 18017.49 | 0.04% | 18000.20 | 18007.44 | 0.04% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 31546.50 | 31206.26 | 1.08% | 31585.50 | 31210.90 | 1.19% | 31575.00 | 31216.65 | 1.13% |
| 7192kB | 31536.00 | 31224.48 | 0.99% | 31626.00 | 31250.31 | 1.19% | 31577.40 | 31234.66 | 1.09% |
| 10622kB | 31599.00 | 31256.97 | 1.08% | 31635.00 | 31262.40 | 1.18% | 31602.00 | 31243.37 | 1.13% |
| 14052kB | 30834.00 | 30536.96 | 0.96% | 31284.00 | 30925.02 | 1.15% | 31219.20 | 30882.54 | 1.08% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 30380.40 | 30350.33 | 0.10% | 30379.07 | 30324.87 | 0.18% | 30386.27 | 30342.36 | 0.14% |
| 7192kB | 29960.51 | 29958.42 | 0.01% | 30399.06 | 30372.37 | 0.09% | 30227.11 | 30208.80 | 0.06% |
| 10622kB | 30284.43 | 30254.44 | 0.10% | 30343.08 | 30304.88 | 0.13% | 30314.29 | 30280.29 | 0.11% |
| 14052kB | 29868.53 | 29830.66 | 0.13% | 29859.20 | 29807.50 | 0.17% | 29867.20 | 29821.41 | 0.15% |


#### Verification of Group L3 with Test ddot


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_ddot](./images/accuracy/haswellEP/L3_ddot.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 12256.00 | 12272.14 | 0.13% | 12244.00 | 12264.35 | 0.17% | 12251.80 | 12269.42 | 0.14% |
| 7192kB | 12248.00 | 12254.98 | 0.06% | 12247.00 | 12274.02 | 0.22% | 12250.00 | 12268.80 | 0.15% |
| 10622kB | 12255.00 | 12268.90 | 0.11% | 12252.00 | 12269.33 | 0.14% | 12253.00 | 12268.57 | 0.13% |
| 14052kB | 12223.00 | 12229.39 | 0.05% | 12194.00 | 12211.54 | 0.14% | 12221.20 | 12230.07 | 0.07% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 32215.94 | 30151.58 | 6.41% | 32203.95 | 30128.56 | 6.44% | 32206.08 | 30136.56 | 6.43% |
| 7192kB | 30897.61 | 28976.00 | 6.22% | 31446.80 | 29470.48 | 6.28% | 31180.74 | 29232.11 | 6.25% |
| 10622kB | 31737.40 | 29731.92 | 6.32% | 31880.03 | 29849.34 | 6.37% | 31816.31 | 29799.78 | 6.34% |
| 14052kB | 31400.15 | 29404.51 | 6.36% | 31493.46 | 29482.67 | 6.38% | 31412.94 | 29411.62 | 6.37% |


#### Verification of Group L3 with Test daxpy


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_daxpy](./images/accuracy/haswellEP/L3_daxpy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 26431.00 | 26435.06 | 0.02% | 26411.00 | 26428.10 | 0.06% | 26428.20 | 26436.03 | 0.03% |
| 7192kB | 26504.00 | 26500.60 | 0.01% | 26200.00 | 26224.26 | 0.09% | 26316.40 | 26328.79 | 0.06% |
| 10622kB | 26521.00 | 26528.42 | 0.03% | 26468.00 | 26477.80 | 0.04% | 26491.00 | 26499.35 | 0.03% |
| 14052kB | 26404.00 | 26401.18 | 0.01% | 26247.00 | 26257.89 | 0.04% | 26374.20 | 26376.37 | 0.02% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 3762kB, 7192kB, 10622kB, 14052kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 3762kB and so on.



![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 3762kB | 29346.00 | 29297.45 | 0.17% | 29326.00 | 29275.43 | 0.17% | 29338.00 | 29288.39 | 0.17% |
| 7192kB | 29352.00 | 29298.27 | 0.18% | 29352.00 | 29273.75 | 0.27% | 29348.80 | 29284.32 | 0.22% |
| 10622kB | 29350.00 | 29293.90 | 0.19% | 29326.00 | 29258.54 | 0.23% | 29344.00 | 29282.86 | 0.21% |
| 14052kB | 28550.00 | 28493.43 | 0.20% | 29230.00 | 29167.65 | 0.21% | 29090.80 | 29031.66 | 0.20% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 12353.00 | 12377.87 | 0.20% | 12334.00 | 12361.23 | 0.22% | 12345.10 | 12370.82 | 0.21% |
| 435096kB | 12343.00 | 12367.27 | 0.20% | 12343.00 | 12370.04 | 0.22% | 12339.10 | 12364.65 | 0.21% |
| 641329kB | 12355.00 | 12379.87 | 0.20% | 12353.00 | 12381.00 | 0.23% | 12341.30 | 12367.32 | 0.21% |
| 847562kB | 12359.00 | 12383.15 | 0.20% | 12344.00 | 12371.43 | 0.22% | 12337.60 | 12363.50 | 0.21% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16765.50 | 16791.29 | 0.15% | 16693.50 | 16729.31 | 0.21% | 16706.55 | 16734.32 | 0.17% |
| 435096kB | 16690.50 | 16715.41 | 0.15% | 16710.00 | 16742.89 | 0.20% | 16697.85 | 16725.33 | 0.16% |
| 641329kB | 16692.00 | 16717.91 | 0.16% | 16690.50 | 16718.78 | 0.17% | 16680.00 | 16706.88 | 0.16% |
| 847562kB | 16630.50 | 16656.10 | 0.15% | 16626.00 | 16660.51 | 0.21% | 16609.95 | 16637.59 | 0.17% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16599.58 | 16625.79 | 0.16% | 16468.92 | 16500.25 | 0.19% | 16527.05 | 16555.10 | 0.17% |
| 435096kB | 16402.26 | 16427.84 | 0.16% | 16343.59 | 16377.54 | 0.21% | 16380.39 | 16408.13 | 0.17% |
| 641329kB | 16450.26 | 16475.40 | 0.15% | 16484.92 | 16512.79 | 0.17% | 16461.99 | 16488.35 | 0.16% |
| 847562kB | 16260.93 | 16286.49 | 0.16% | 16312.93 | 16342.46 | 0.18% | 16322.53 | 16349.60 | 0.17% |


#### Verification of Group MEM with Test ddot


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_ddot](./images/accuracy/haswellEP/MEM_ddot.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 11157.00 | 11181.90 | 0.22% | 11154.00 | 11183.47 | 0.26% | 11148.50 | 11175.29 | 0.24% |
| 435096kB | 11183.00 | 11206.75 | 0.21% | 11142.00 | 11169.05 | 0.24% | 11163.20 | 11188.65 | 0.23% |
| 641329kB | 11158.00 | 11182.44 | 0.22% | 11150.00 | 11176.06 | 0.23% | 11155.00 | 11180.33 | 0.23% |
| 847562kB | 11156.00 | 11179.94 | 0.21% | 11132.00 | 11162.74 | 0.28% | 11154.20 | 11180.00 | 0.23% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 15848.75 | 15871.63 | 0.14% | 15847.50 | 15874.18 | 0.17% | 15856.38 | 15881.05 | 0.16% |
| 435096kB | 15852.50 | 15875.45 | 0.14% | 15887.50 | 15918.17 | 0.19% | 15885.25 | 15910.77 | 0.16% |
| 641329kB | 15923.75 | 15947.12 | 0.15% | 15876.25 | 15907.68 | 0.20% | 15915.25 | 15940.06 | 0.16% |
| 847562kB | 15791.25 | 15814.75 | 0.15% | 15793.75 | 15820.52 | 0.17% | 15809.25 | 15833.85 | 0.16% |


#### Verification of Group MEM with Test daxpy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_daxpy](./images/accuracy/haswellEP/MEM_daxpy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 17031.00 | 17057.25 | 0.15% | 16971.00 | 17000.09 | 0.17% | 17005.70 | 17033.26 | 0.16% |
| 435096kB | 17058.00 | 17084.66 | 0.16% | 17039.00 | 17069.61 | 0.18% | 17041.20 | 17069.25 | 0.16% |
| 641329kB | 17032.00 | 17058.34 | 0.15% | 17039.00 | 17071.93 | 0.19% | 17060.00 | 17088.14 | 0.16% |
| 847562kB | 17016.00 | 17042.64 | 0.16% | 17043.00 | 17071.71 | 0.17% | 17047.40 | 17075.27 | 0.16% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 228863kB and so on.



![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 16918.00 | 16943.41 | 0.15% | 16930.00 | 16960.57 | 0.18% | 16906.20 | 16933.77 | 0.16% |
| 435096kB | 16916.00 | 16942.20 | 0.15% | 16944.00 | 16973.19 | 0.17% | 16949.80 | 16977.53 | 0.16% |
| 641329kB | 16956.00 | 16982.12 | 0.15% | 16970.00 | 16999.98 | 0.18% | 16952.80 | 16980.42 | 0.16% |
| 847562kB | 16940.00 | 16965.62 | 0.15% | 16918.00 | 16945.99 | 0.17% | 16942.80 | 16969.89 | 0.16% |


### Verification of Group UOPS_RETIRED_ANY

#### Verification of Group UOPS_RETIRED_ANY with Test triad


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_UOPS_RETIRED_ANY_triad](./images/accuracy/haswellEP/UOPS_RETIRED_ANY_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 2950186800.00 | 2952461000.00 | 0.08% | 2950186800.00 | 2952534000.00 | 0.08% | 2950186800.00 | 2952490400.00 | 0.08% |
| 435096kB | 2957292690.00 | 2959560000.00 | 0.08% | 2957292690.00 | 2959634000.00 | 0.08% | 2957292690.00 | 2959580200.00 | 0.08% |
| 641329kB | 2855917740.00 | 2858093000.00 | 0.08% | 2855917740.00 | 2858155000.00 | 0.08% | 2855917740.00 | 2858132000.00 | 0.08% |
| 847562kB | 2781062760.00 | 2783196000.00 | 0.08% | 2979710100.00 | 2982115000.00 | 0.08% | 2900251164.00 | 2902523200.00 | 0.08% |


#### Verification of Group UOPS_RETIRED_ANY with Test daxpy


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_UOPS_RETIRED_ANY_daxpy](./images/accuracy/haswellEP/UOPS_RETIRED_ANY_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 4183901280.00 | 4185930000.00 | 0.05% | 3997950112.00 | 4000027000.00 | 0.05% | 4239686630.40 | 4241792000.00 | 0.05% |
| 435096kB | 4242186000.00 | 4244206000.00 | 0.05% | 4595701500.00 | 4598005000.00 | 0.05% | 4348240650.00 | 4350384200.00 | 0.05% |
| 641329kB | 4429178130.00 | 4431329000.00 | 0.05% | 3908098350.00 | 3910170000.00 | 0.05% | 4220746218.00 | 4222859600.00 | 0.05% |
| 847562kB | 4476186728.00 | 4478330000.00 | 0.05% | 4476186728.00 | 4478438000.00 | 0.05% | 4476186728.00 | 4478384600.00 | 0.05% |


#### Verification of Group UOPS_RETIRED_ANY with Test ddot


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_UOPS_RETIRED_ANY_ddot](./images/accuracy/haswellEP/UOPS_RETIRED_ANY_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 3089650176.00 | 3091666000.00 | 0.07% | 3089650176.00 | 3091801000.00 | 0.07% | 3089650176.00 | 3091761000.00 | 0.07% |
| 435096kB | 3059268750.00 | 3061321000.00 | 0.07% | 3059268750.00 | 3061467000.00 | 0.07% | 3059268750.00 | 3061402600.00 | 0.07% |
| 641329kB | 2885980320.00 | 2887957000.00 | 0.07% | 3066354090.00 | 3068527000.00 | 0.07% | 3030279336.00 | 3032375200.00 | 0.07% |
| 847562kB | 2860521696.00 | 2862434000.00 | 0.07% | 2860521696.00 | 2862604000.00 | 0.07% | 2955872419.20 | 2957905400.00 | 0.07% |


#### Verification of Group UOPS_RETIRED_ANY with Test stream


Benchmark performed with data sizes: 228863kB, 435096kB, 641329kB, 847562kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 228863kB and so on.



![haswellEP_UOPS_RETIRED_ANY_stream](./images/accuracy/haswellEP/UOPS_RETIRED_ANY_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 228863kB | 3285136842.00 | 3287349000.00 | 0.07% | 3285136842.00 | 3287441000.00 | 0.07% | 3285136842.00 | 3287398000.00 | 0.07% |
| 435096kB | 3299478000.00 | 3301690000.00 | 0.07% | 3299478000.00 | 3301757000.00 | 0.07% | 3275910300.00 | 3278137000.00 | 0.07% |
| 641329kB | 3300171940.00 | 3302366000.00 | 0.07% | 3300171940.00 | 3302455000.00 | 0.07% | 3300171940.00 | 3302404200.00 | 0.07% |
| 847562kB | 3213672280.00 | 3215806000.00 | 0.07% | 3213672280.00 | 3215895000.00 | 0.07% | 3213672280.00 | 3215855400.00 | 0.07% |


