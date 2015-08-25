# Accuracy Tests for Intel Core 2 45nm processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU           X5482  @ 3.20GHz<br>
CPU stepping: 6<br>
Sockets: 2<br>
Cores per socket: 4<br>
Threads per core: 1<br>
Total number of processing units: 8<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| BRANCH | load, triad, copy, store, stream |
| INST_RETIRED_ANY | load, daxpy, stream, ddot, triad, copy, store |
| DATA | triad, copy, stream, store |
| FLOPS_DP | triad, stream |
| FLOPS_SP | sum |
| L2 | load, triad, copy, stream, store |
| MEM | load, triad, copy, stream, store |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_BRANCH_load](./images/accuracy/core2/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | 0.34% |
| 1MB | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_BRANCH_triad](./images/accuracy/core2/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | 1.32% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | 0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_BRANCH_copy](./images/accuracy/core2/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | 0.31% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_BRANCH_store](./images/accuracy/core2/BRANCH_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.21% |
| 1MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_BRANCH_stream](./images/accuracy/core2/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | 0.95% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | 0.01% |
| 4MB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


### Verification of Group INST_RETIRED_ANY

#### Verification of Group INST_RETIRED_ANY with Test load


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_load](./images/accuracy/core2/INST_RETIRED_ANY_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 558094366.00 | 558098900.00 | 0.00% | 558094366.00 | 558098900.00 | 0.00% | 558094366.00 | 558098900.00 | 0.00% |
| 424959kB | 730398256.00 | 730402700.00 | 0.00% | 730398256.00 | 730402700.00 | 0.00% | 730398256.00 | 730402700.00 | 0.00% |
| 633445kB | 1088733596.00 | 1088738000.00 | 0.00% | 1088733596.00 | 1088738000.00 | 0.00% | 1088733596.00 | 1088738000.00 | 0.00% |
| 841931kB | 1447068826.00 | 1447074000.00 | 0.00% | 1447068826.00 | 1447074000.00 | 0.00% | 1447068826.00 | 1447074000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test daxpy


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_daxpy](./images/accuracy/core2/INST_RETIRED_ANY_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 899715757.00 | 899720300.00 | 0.00% | 899715757.00 | 899720300.00 | 0.00% | 899715757.00 | 899720300.00 | 0.00% |
| 424959kB | 1261596977.00 | 1261601000.00 | 0.00% | 1261596977.00 | 1261601000.00 | 0.00% | 1261596977.00 | 1261601000.00 | 0.00% |
| 633445kB | 1880539837.00 | 1880545000.00 | 0.00% | 1880539837.00 | 1880545000.00 | 0.00% | 1880539837.00 | 1880545000.00 | 0.00% |
| 841931kB | 2499482507.00 | 2499487000.00 | 0.00% | 2499482507.00 | 2499487000.00 | 0.00% | 2499482507.00 | 2499487000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test stream


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_stream](./images/accuracy/core2/INST_RETIRED_ANY_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 642654212.00 | 642658800.00 | 0.00% | 642654212.00 | 642658800.00 | 0.00% | 642654212.00 | 642658800.00 | 0.00% |
| 424959kB | 841064657.00 | 841069100.00 | 0.00% | 841064657.00 | 841069200.00 | 0.00% | 841064657.00 | 841069160.00 | 0.00% |
| 633445kB | 1253693167.00 | 1253698000.00 | 0.00% | 1253693167.00 | 1253698000.00 | 0.00% | 1253693167.00 | 1253698000.00 | 0.00% |
| 841931kB | 1666321677.00 | 1666326000.00 | 0.00% | 1666321677.00 | 1666326000.00 | 0.00% | 1666321677.00 | 1666326000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test ddot


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_ddot](./images/accuracy/core2/INST_RETIRED_ANY_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 761037767.00 | 761042300.00 | 0.00% | 761037767.00 | 761042300.00 | 0.00% | 761037767.00 | 761042300.00 | 0.00% |
| 424959kB | 995997617.00 | 996002100.00 | 0.00% | 995997617.00 | 996002100.00 | 0.00% | 995997617.00 | 996002100.00 | 0.00% |
| 633445kB | 1484636717.00 | 1484641000.00 | 0.00% | 1484636717.00 | 1484641000.00 | 0.00% | 1484636717.00 | 1484641000.00 | 0.00% |
| 841931kB | 1973275667.00 | 1973280000.00 | 0.00% | 1973275667.00 | 1973280000.00 | 0.00% | 1973275667.00 | 1973280000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test triad


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_triad](./images/accuracy/core2/INST_RETIRED_ANY_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 481990591.00 | 481995100.00 | 0.00% | 481990591.00 | 481995100.00 | 0.00% | 481990591.00 | 481995100.00 | 0.00% |
| 424959kB | 630798496.00 | 630803000.00 | 0.00% | 630798496.00 | 630803000.00 | 0.00% | 630798496.00 | 630803000.00 | 0.00% |
| 633445kB | 940269926.00 | 940274600.00 | 0.00% | 940269926.00 | 940274600.00 | 0.00% | 940269926.00 | 940274600.00 | 0.00% |
| 841931kB | 1249741166.00 | 1249746000.00 | 0.00% | 1249741166.00 | 1249746000.00 | 0.00% | 1249741166.00 | 1249746000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test copy


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_copy](./images/accuracy/core2/INST_RETIRED_ANY_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 520888076.00 | 520892600.00 | 0.00% | 520888076.00 | 520892600.00 | 0.00% | 520888076.00 | 520892600.00 | 0.00% |
| 424959kB | 730398256.00 | 730402700.00 | 0.00% | 730398256.00 | 730402700.00 | 0.00% | 730398256.00 | 730402700.00 | 0.00% |
| 633445kB | 1088733596.00 | 1088738000.00 | 0.00% | 1088733596.00 | 1088738000.00 | 0.00% | 1088733596.00 | 1088738000.00 | 0.00% |
| 841931kB | 1447068826.00 | 1447074000.00 | 0.00% | 1447068826.00 | 1447074000.00 | 0.00% | 1447068826.00 | 1447074000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test store


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 216473kB and so on.



![core2_INST_RETIRED_ANY_store](./images/accuracy/core2/INST_RETIRED_ANY_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 568241624.00 | 568246100.00 | 0.00% | 568241624.00 | 568246100.00 | 0.00% | 568241624.00 | 568246100.00 | 0.00% |
| 424959kB | 929597780.00 | 929602300.00 | 0.00% | 929597780.00 | 929602300.00 | 0.00% | 929597780.00 | 929602300.00 | 0.00% |
| 633445kB | 1385660940.00 | 1385666000.00 | 0.00% | 1385660940.00 | 1385666000.00 | 0.00% | 1385660940.00 | 1385666000.00 | 0.00% |
| 841931kB | 1841724030.00 | 1841729000.00 | 0.00% | 1841724030.00 | 1841729000.00 | 0.00% | 1841724030.00 | 1841729000.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_DATA_triad](./images/accuracy/core2/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | 0.56% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | 0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 0.00 | 0.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_DATA_copy](./images/accuracy/core2/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.42% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_DATA_stream](./images/accuracy/core2/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.10% | 2.00 | 2.00 | -0.10% | 2.00 | 2.00 | 0.08% |
| 1MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 4MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 1GB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![core2_DATA_store](./images/accuracy/core2/DATA_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.01 | 0.00% |
| 1MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 4MB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |
| 1GB | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% | 0.00 | 0.00 | 0.00% |


### Verification of Group FLOPS_DP

#### Verification of Group FLOPS_DP with Test triad


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![core2_FLOPS_DP_triad](./images/accuracy/core2/FLOPS_DP_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2072.00 | 2072.88 | 0.04% | 2072.00 | 2073.07 | 0.05% | 2072.00 | 2073.02 | 0.04% |
| 24kB | 2073.00 | 2073.28 | 0.01% | 2077.00 | 2078.11 | 0.05% | 2076.00 | 2076.59 | 0.03% |
| 128kB | 1234.00 | 1234.28 | 0.02% | 1234.00 | 1234.76 | 0.06% | 1234.00 | 1234.45 | 0.03% |
| 2MB | 1230.00 | 1230.21 | 0.02% | 1229.00 | 1230.14 | 0.09% | 1229.20 | 1230.04 | 0.06% |
| 1GB | 213.00 | 213.82 | 0.38% | 213.00 | 213.86 | 0.40% | 213.00 | 213.84 | 0.35% |


#### Verification of Group FLOPS_DP with Test stream


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![core2_FLOPS_DP_stream](./images/accuracy/core2/FLOPS_DP_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3111.00 | 3111.45 | 0.01% | 3110.00 | 3111.38 | 0.04% | 3110.90 | 3111.50 | 0.02% |
| 24kB | 3154.00 | 3154.41 | 0.01% | 3153.00 | 3154.35 | 0.04% | 3152.10 | 3153.23 | 0.03% |
| 128kB | 1728.00 | 1728.97 | 0.06% | 1728.00 | 1729.12 | 0.06% | 1728.00 | 1729.06 | 0.06% |
| 2MB | 1715.00 | 1715.23 | 0.01% | 1713.00 | 1714.16 | 0.07% | 1714.10 | 1714.70 | 0.03% |
| 1GB | 280.00 | 280.85 | 0.30% | 280.00 | 280.90 | 0.32% | 280.00 | 280.87 | 0.28% |


### Verification of Group FLOPS_SP

#### Verification of Group FLOPS_SP with Test sum


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![core2_FLOPS_SP_sum](./images/accuracy/core2/FLOPS_SP_sum.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 12565.00 | 12566.65 | 0.01% | 12564.00 | 12566.59 | 0.02% | 12564.20 | 12566.42 | 0.02% |
| 128kB | 5748.00 | 5748.96 | 0.02% | 5747.00 | 5748.69 | 0.03% | 5748.20 | 5749.43 | 0.02% |
| 2MB | 5727.00 | 5727.73 | 0.01% | 5734.00 | 5735.59 | 0.03% | 5730.40 | 5731.55 | 0.02% |
| 1GB | 869.00 | 869.41 | 0.05% | 869.00 | 869.60 | 0.07% | 869.00 | 869.49 | 0.05% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![core2_L2_load](./images/accuracy/core2/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 14163.00 | 14198.37 | 0.25% | 14171.00 | 14210.10 | 0.28% | 14166.00 | 14202.32 | 0.21% |
| 129kB | 14188.00 | 14223.24 | 0.25% | 14188.00 | 14223.58 | 0.25% | 14187.00 | 14222.38 | 0.20% |
| 173kB | 14187.00 | 14220.37 | 0.24% | 14185.00 | 14219.43 | 0.24% | 14186.40 | 14220.09 | 0.19% |
| 217kB | 14177.00 | 14210.40 | 0.24% | 14179.00 | 14213.05 | 0.24% | 14177.60 | 14211.35 | 0.19% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![core2_L2_triad](./images/accuracy/core2/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 24657.50 | 26690.61 | 8.25% | 24608.75 | 26828.31 | 9.02% | 24642.25 | 26755.54 | 6.85% |
| 129kB | 24603.75 | 26826.92 | 9.04% | 24606.25 | 26831.15 | 9.04% | 24606.75 | 26831.05 | 7.23% |
| 173kB | 24607.50 | 26829.62 | 9.03% | 24611.25 | 26834.46 | 9.03% | 24609.00 | 26831.53 | 7.23% |
| 217kB | 24601.25 | 26821.27 | 9.02% | 24607.50 | 26829.66 | 9.03% | 24605.75 | 26827.14 | 7.22% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![core2_L2_copy](./images/accuracy/core2/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 31177.50 | 31230.66 | 0.17% | 31155.00 | 31214.57 | 0.19% | 31176.90 | 31233.27 | 0.15% |
| 129kB | 31038.00 | 31088.89 | 0.16% | 31063.50 | 31116.65 | 0.17% | 31061.40 | 31113.00 | 0.13% |
| 173kB | 31065.00 | 31114.80 | 0.16% | 31053.00 | 31103.80 | 0.16% | 31054.80 | 31105.07 | 0.13% |
| 217kB | 31032.00 | 31081.03 | 0.16% | 28609.50 | 28656.20 | 0.16% | 30519.60 | 30568.56 | 0.13% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![core2_L2_stream](./images/accuracy/core2/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 27491.31 | 27547.05 | 0.20% | 27441.98 | 27504.65 | 0.23% | 27457.71 | 27518.25 | 0.18% |
| 129kB | 27431.31 | 27484.92 | 0.20% | 27435.31 | 27489.81 | 0.20% | 27431.85 | 27485.73 | 0.16% |
| 173kB | 27440.65 | 27491.39 | 0.18% | 27445.98 | 27497.56 | 0.19% | 27441.71 | 27492.84 | 0.15% |
| 217kB | 27441.98 | 27492.22 | 0.18% | 27437.98 | 27489.08 | 0.19% | 27389.18 | 27439.69 | 0.15% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![core2_L2_store](./images/accuracy/core2/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 29706.00 | 29743.57 | 0.13% | 29780.00 | 29822.68 | 0.14% | 29803.60 | 29843.97 | 0.11% |
| 129kB | 29502.00 | 29537.88 | 0.12% | 29530.00 | 29566.85 | 0.12% | 29518.40 | 29554.68 | 0.10% |
| 173kB | 29532.00 | 29566.80 | 0.12% | 29524.00 | 29560.39 | 0.12% | 29529.60 | 29565.29 | 0.10% |
| 217kB | 26708.00 | 26739.61 | 0.12% | 29512.00 | 29549.01 | 0.13% | 27394.00 | 27427.38 | 0.10% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 216473kB and so on.



![core2_MEM_load](./images/accuracy/core2/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 3420.00 | 3429.52 | 0.28% | 3417.00 | 3427.36 | 0.30% | 3420.10 | 3430.00 | 0.26% |
| 424959kB | 3421.00 | 3430.28 | 0.27% | 3420.00 | 3430.15 | 0.30% | 3420.40 | 3430.08 | 0.26% |
| 633445kB | 3421.00 | 3429.88 | 0.26% | 3420.00 | 3429.89 | 0.29% | 3420.50 | 3429.90 | 0.25% |
| 841931kB | 3421.00 | 3429.89 | 0.26% | 3420.00 | 3429.86 | 0.29% | 3420.40 | 3429.75 | 0.25% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 216473kB and so on.



![core2_MEM_triad](./images/accuracy/core2/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 4277.50 | 4090.97 | -4.36% | 4276.25 | 4086.82 | -4.43% | 4277.25 | 4088.73 | 3.96% |
| 424959kB | 4276.25 | 4088.68 | -4.39% | 4277.50 | 4087.64 | -4.44% | 4277.12 | 4088.37 | 3.97% |
| 633445kB | 4296.25 | 4105.12 | -4.45% | 4297.50 | 4105.24 | -4.47% | 4297.12 | 4105.28 | 4.02% |
| 841931kB | 4276.25 | 4088.11 | -4.40% | 4277.50 | 4086.00 | -4.48% | 4276.50 | 4086.25 | 4.00% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 216473kB and so on.



![core2_MEM_copy](./images/accuracy/core2/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 4710.00 | 4350.78 | -7.63% | 4710.00 | 4349.57 | -7.65% | 4710.15 | 4350.27 | 6.88% |
| 424959kB | 4710.00 | 4350.43 | -7.63% | 4711.50 | 4349.77 | -7.68% | 4710.75 | 4349.84 | 6.89% |
| 633445kB | 4710.00 | 4353.84 | -7.56% | 4710.00 | 4353.08 | -7.58% | 4710.00 | 4353.44 | 6.81% |
| 841931kB | 4710.00 | 4349.96 | -7.64% | 4710.00 | 4349.00 | -7.66% | 4710.00 | 4349.32 | 6.89% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 216473kB and so on.



![core2_MEM_stream](./images/accuracy/core2/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 4493.22 | 4240.22 | -5.63% | 4495.89 | 4241.05 | -5.67% | 4495.22 | 4241.53 | 5.08% |
| 424959kB | 4494.55 | 4241.06 | -5.64% | 4494.55 | 4240.00 | -5.66% | 4494.55 | 4240.65 | 5.09% |
| 633445kB | 4494.55 | 4243.93 | -5.58% | 4495.89 | 4244.00 | -5.60% | 4494.82 | 4243.57 | 5.03% |
| 841931kB | 4493.22 | 4240.01 | -5.64% | 4494.55 | 4239.53 | -5.67% | 4493.75 | 4239.70 | 5.09% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 216473kB, 424959kB, 633445kB, 841931kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 216473kB and so on.



![core2_MEM_store](./images/accuracy/core2/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 216473kB | 5576.00 | 4905.46 | -12.03% | 5576.00 | 4902.17 | -12.08% | 5576.00 | 4903.79 | 10.85% |
| 424959kB | 5576.00 | 4901.10 | -12.10% | 5576.00 | 4899.46 | -12.13% | 5575.60 | 4900.11 | 10.90% |
| 633445kB | 5576.00 | 4898.71 | -12.15% | 5576.00 | 4897.82 | -12.16% | 5576.00 | 4898.41 | 10.94% |
| 841931kB | 5576.00 | 4898.22 | -12.16% | 5576.00 | 4897.12 | -12.17% | 5576.00 | 4897.97 | 10.95% |


