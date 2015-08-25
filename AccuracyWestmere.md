# Accuracy Tests for Intel Core Westmere processor

## Hardware description
CPU name: Intel(R) Xeon(R) CPU           X5670  @ 2.93GHz<br>
CPU stepping: 1<br>
Sockets: 2<br>
Cores per socket: 6<br>
Threads per core: 2<br>
Total number of processing units: 24<br>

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
| L3 | load, triad, copy, stream, store |
| MEM | load, triad, copy, stream, store |
| UOPS_RETIRED_ANY | triad, daxpy, ddot, stream |


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group BRANCH

#### Verification of Group BRANCH with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_BRANCH_load](./images/accuracy/westmere/BRANCH_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | -0.43% | 11.00 | 10.95 | 0.34% |
| 1MB | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | -0.01% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_BRANCH_triad](./images/accuracy/westmere/BRANCH_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | -1.65% | 19.00 | 18.69 | 1.32% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | 0.02% |
| 4MB | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | -0.01% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


#### Verification of Group BRANCH with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_BRANCH_copy](./images/accuracy/westmere/BRANCH_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | -0.38% | 11.00 | 10.96 | 0.31% |
| 1MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 4MB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |
| 1GB | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% | 11.00 | 11.00 | 0.00% |


#### Verification of Group BRANCH with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_BRANCH_store](./images/accuracy/westmere/BRANCH_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.26% | 7.00 | 7.02 | 0.21% |
| 1MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 4MB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |
| 1GB | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% | 7.00 | 7.00 | 0.00% |


#### Verification of Group BRANCH with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_BRANCH_stream](./images/accuracy/westmere/BRANCH_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | -1.19% | 19.00 | 18.77 | 0.95% |
| 1MB | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | -0.02% | 19.00 | 19.00 | 0.01% |
| 4MB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |
| 1GB | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% | 19.00 | 19.00 | 0.00% |


### Verification of Group INST_RETIRED_ANY

#### Verification of Group INST_RETIRED_ANY with Test load


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_load](./images/accuracy/westmere/INST_RETIRED_ANY_load.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 1764919920.00 | 1764925000.00 | 0.00% | 1764919920.00 | 1764925000.00 | 0.00% | 1764919920.00 | 1764925000.00 | 0.00% |
| 430488kB | 1775763016.00 | 1775768000.00 | 0.00% | 1775763016.00 | 1775768000.00 | 0.00% | 1775763016.00 | 1775768000.00 | 0.00% |
| 637745kB | 1753798656.00 | 1753803000.00 | 0.00% | 1753798656.00 | 1753803000.00 | 0.00% | 1753798656.00 | 1753803000.00 | 0.00% |
| 845002kB | 1742816608.00 | 1742821000.00 | 0.00% | 1742816608.00 | 1742821000.00 | 0.00% | 1742816608.00 | 1742821000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test daxpy


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_daxpy](./images/accuracy/westmere/INST_RETIRED_ANY_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 2319509377.00 | 2319514000.00 | 0.00% | 2253237681.00 | 2253243000.00 | 0.00% | 2306255037.80 | 2306259800.00 | 0.00% |
| 430488kB | 2300420267.00 | 2300425000.00 | 0.00% | 2172619142.00 | 2172624000.00 | 0.00% | 2198179367.00 | 2198184200.00 | 0.00% |
| 637745kB | 2082635902.00 | 2082640000.00 | 0.00% | 2271966437.00 | 2271971000.00 | 0.00% | 2196234223.00 | 2196238600.00 | 0.00% |
| 845002kB | 2508599657.00 | 2508604000.00 | 0.00% | 2508599657.00 | 2508604000.00 | 0.00% | 2508599657.00 | 2508604000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test stream


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_stream](./images/accuracy/westmere/INST_RETIRED_ANY_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 1678882501.00 | 1678888000.00 | 0.00% | 1678882501.00 | 1678888000.00 | 0.00% | 1678882501.00 | 1678888000.00 | 0.00% |
| 430488kB | 1618814267.00 | 1618819000.00 | 0.00% | 1704015017.00 | 1704020000.00 | 0.00% | 1635854417.00 | 1635859200.00 | 0.00% |
| 637745kB | 1640864736.00 | 1640869000.00 | 0.00% | 1640864736.00 | 1640869000.00 | 0.00% | 1640864736.00 | 1640869000.00 | 0.00% |
| 845002kB | 1672399777.00 | 1672404000.00 | 0.00% | 1672399777.00 | 1672404000.00 | 0.00% | 1672399777.00 | 1672404000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test ddot


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_ddot](./images/accuracy/westmere/INST_RETIRED_ANY_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 2511348497.00 | 2511354000.00 | 0.00% | 2511348497.00 | 2511354000.00 | 0.00% | 2521812449.00 | 2521818000.00 | 0.00% |
| 430488kB | 2522390642.00 | 2522395000.00 | 0.00% | 2522390642.00 | 2522395000.00 | 0.00% | 2522390642.00 | 2522395000.00 | 0.00% |
| 637745kB | 2541015092.00 | 2541020000.00 | 0.00% | 2541015092.00 | 2541020000.00 | 0.00% | 2541015092.00 | 2541020000.00 | 0.00% |
| 845002kB | 2376568097.00 | 2376573000.00 | 0.00% | 2376568097.00 | 2376573000.00 | 0.00% | 2376568097.00 | 2376573000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test triad


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_triad](./images/accuracy/westmere/INST_RETIRED_ANY_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 1292298088.00 | 1292303000.00 | 0.00% | 1292298088.00 | 1292303000.00 | 0.00% | 1292298088.00 | 1292303000.00 | 0.00% |
| 430488kB | 1278011076.00 | 1278016000.00 | 0.00% | 1278011076.00 | 1278016000.00 | 0.00% | 1278011076.00 | 1278016000.00 | 0.00% |
| 637745kB | 1230648370.00 | 1230653000.00 | 0.00% | 1230648370.00 | 1230653000.00 | 0.00% | 1230648370.00 | 1230653000.00 | 0.00% |
| 845002kB | 1254299836.00 | 1254304000.00 | 0.00% | 1254299836.00 | 1254304000.00 | 0.00% | 1254299836.00 | 1254304000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test copy


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_copy](./images/accuracy/westmere/INST_RETIRED_ANY_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 1342873856.00 | 1342879000.00 | 0.00% | 1381241680.00 | 1381247000.00 | 0.00% | 1350547420.80 | 1350552600.00 | 0.00% |
| 430488kB | 1331822266.00 | 1331827000.00 | 0.00% | 1331822266.00 | 1331827000.00 | 0.00% | 1331822266.00 | 1331827000.00 | 0.00% |
| 637745kB | 1315348996.00 | 1315353000.00 | 0.00% | 1315348996.00 | 1315353000.00 | 0.00% | 1315348996.00 | 1315353000.00 | 0.00% |
| 845002kB | 1452347176.00 | 1452352000.00 | 0.00% | 1452347176.00 | 1452352000.00 | 0.00% | 1452347176.00 | 1452352000.00 | 0.00% |


#### Verification of Group INST_RETIRED_ANY with Test store


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_INST_RETIRED_ANY_store](./images/accuracy/westmere/INST_RETIRED_ANY_store.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 1416121524.00 | 1416126000.00 | 0.00% | 1416121524.00 | 1416126000.00 | 0.00% | 1416121524.00 | 1416126000.00 | 0.00% |
| 430488kB | 1318369520.00 | 1318374000.00 | 0.00% | 1318369520.00 | 1318374000.00 | 0.00% | 1318369520.00 | 1318374000.00 | 0.00% |
| 637745kB | 1395067190.00 | 1395072000.00 | 0.00% | 1395067190.00 | 1395072000.00 | 0.00% | 1395067190.00 | 1395072000.00 | 0.00% |
| 845002kB | 1848441860.00 | 1848446000.00 | 0.00% | 1848441860.00 | 1848446000.00 | 0.00% | 1848441860.00 | 1848446000.00 | 0.00% |


### Verification of Group DATA

#### Verification of Group DATA with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_DATA_triad](./images/accuracy/westmere/DATA_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | -0.70% | 3.00 | 2.98 | 0.56% |
| 1MB | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | -0.01% | 3.00 | 3.00 | 0.01% |
| 4MB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |
| 1GB | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% | 3.00 | 3.00 | 0.00% |


#### Verification of Group DATA with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_DATA_copy](./images/accuracy/westmere/DATA_copy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.53% | 1.00 | 1.01 | 0.42% |
| 1MB | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% | 1.00 | 1.00 | 0.01% |
| 4MB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |
| 1GB | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% | 1.00 | 1.00 | 0.00% |


#### Verification of Group DATA with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_DATA_stream](./images/accuracy/westmere/DATA_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2.00 | 2.00 | -0.10% | 2.00 | 2.00 | -0.10% | 2.00 | 2.00 | 0.08% |
| 1MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 4MB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |
| 1GB | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% | 2.00 | 2.00 | 0.00% |


#### Verification of Group DATA with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![westmere_DATA_store](./images/accuracy/westmere/DATA_store.jpg)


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



![westmere_FLOPS_DP_triad](./images/accuracy/westmere/FLOPS_DP_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 1905.00 | 1905.86 | 0.04% | 1905.00 | 1906.45 | 0.08% | 1905.00 | 1906.25 | 0.06% |
| 24kB | 1916.00 | 1916.61 | 0.03% | 1913.00 | 1914.38 | 0.07% | 1914.60 | 1915.53 | 0.05% |
| 128kB | 1615.00 | 1615.44 | 0.03% | 1619.00 | 1620.20 | 0.07% | 1600.90 | 1601.73 | 0.04% |
| 2MB | 1253.00 | 1253.25 | 0.02% | 1252.00 | 1253.14 | 0.09% | 1252.20 | 1252.91 | 0.05% |
| 1GB | 549.00 | 549.61 | 0.11% | 548.00 | 549.43 | 0.26% | 547.80 | 548.71 | 0.16% |


#### Verification of Group FLOPS_DP with Test stream


Benchmark performed with data sizes: 12kB, 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![westmere_FLOPS_DP_stream](./images/accuracy/westmere/FLOPS_DP_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 2835.00 | 2835.81 | 0.03% | 2844.00 | 2845.78 | 0.06% | 2843.50 | 2844.62 | 0.04% |
| 24kB | 2887.00 | 2887.93 | 0.03% | 2886.00 | 2887.58 | 0.05% | 2886.60 | 2887.82 | 0.04% |
| 128kB | 1995.00 | 2027.51 | 1.63% | 1991.00 | 2024.56 | 1.69% | 1991.50 | 2024.49 | 1.49% |
| 2MB | 1541.00 | 1614.04 | 4.74% | 1540.00 | 1613.88 | 4.80% | 1540.20 | 1613.67 | 4.29% |
| 1GB | 721.00 | 777.17 | 7.79% | 715.00 | 771.44 | 7.89% | 717.30 | 773.45 | 7.05% |


### Verification of Group FLOPS_SP

#### Verification of Group FLOPS_SP with Test sum


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![westmere_FLOPS_SP_sum](./images/accuracy/westmere/FLOPS_SP_sum.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 11521.00 | 11523.91 | 0.03% | 11517.00 | 11520.76 | 0.03% | 11520.70 | 11523.97 | 0.03% |
| 128kB | 6886.00 | 6888.28 | 0.03% | 6887.00 | 6891.03 | 0.06% | 6877.40 | 6880.25 | 0.04% |
| 2MB | 5527.00 | 5568.59 | 0.75% | 5522.00 | 5565.85 | 0.79% | 5520.70 | 5563.55 | 0.70% |
| 1GB | 3076.00 | 3208.62 | 4.31% | 3077.00 | 3210.84 | 4.35% | 3076.40 | 3209.52 | 3.89% |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmere_L2_load](./images/accuracy/westmere/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 15088.00 | 15194.46 | 0.71% | 15109.00 | 15215.78 | 0.71% | 15127.60 | 15234.28 | 0.56% |
| 129kB | 15136.00 | 15207.45 | 0.47% | 15115.00 | 15187.08 | 0.48% | 15129.80 | 15201.57 | 0.38% |
| 173kB | 15109.00 | 15162.90 | 0.36% | 14967.00 | 15021.34 | 0.36% | 15015.20 | 15069.28 | 0.29% |
| 217kB | 15100.00 | 15143.79 | 0.29% | 14900.00 | 14943.83 | 0.29% | 15003.40 | 15047.27 | 0.23% |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmere_L2_triad](./images/accuracy/westmere/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 32245.00 | 32459.17 | 0.66% | 31577.50 | 31794.59 | 0.69% | 32127.50 | 32346.43 | 0.54% |
| 129kB | 31581.25 | 31752.83 | 0.54% | 32295.00 | 32476.34 | 0.56% | 32139.25 | 32317.94 | 0.44% |
| 173kB | 32190.00 | 32322.34 | 0.41% | 31030.00 | 31171.93 | 0.46% | 31753.50 | 31890.02 | 0.35% |
| 217kB | 31921.25 | 32031.98 | 0.35% | 30567.50 | 30683.91 | 0.38% | 31253.00 | 31366.55 | 0.29% |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmere_L2_copy](./images/accuracy/westmere/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 37344.00 | 37500.43 | 0.42% | 37329.00 | 37486.07 | 0.42% | 37291.20 | 37447.71 | 0.34% |
| 129kB | 37387.50 | 37513.36 | 0.34% | 37408.50 | 37541.58 | 0.36% | 37384.20 | 37515.81 | 0.28% |
| 173kB | 37441.50 | 37548.83 | 0.29% | 37378.50 | 37486.38 | 0.29% | 37381.80 | 37489.63 | 0.23% |
| 217kB | 35265.00 | 35326.26 | 0.17% | 36267.00 | 36330.75 | 0.18% | 36155.70 | 36218.99 | 0.14% |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmere_L2_stream](./images/accuracy/westmere/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 31819.20 | 32062.09 | 0.76% | 31823.20 | 32067.87 | 0.77% | 31860.00 | 32103.60 | 0.61% |
| 129kB | 31896.54 | 32059.69 | 0.51% | 31860.54 | 32024.76 | 0.52% | 31896.27 | 32060.07 | 0.41% |
| 173kB | 31872.54 | 31980.26 | 0.34% | 31269.88 | 31392.07 | 0.39% | 31753.07 | 31863.07 | 0.28% |
| 217kB | 31860.54 | 31948.31 | 0.28% | 29253.94 | 29380.63 | 0.43% | 30417.11 | 30522.40 | 0.29% |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 85kB, 129kB, 173kB, 217kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 85kB and so on.



![westmere_L2_store](./images/accuracy/westmere/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 85kB | 41466.00 | 41627.77 | 0.39% | 41428.00 | 41591.22 | 0.39% | 41437.60 | 41599.84 | 0.31% |
| 129kB | 41562.00 | 41680.56 | 0.29% | 41438.00 | 41557.30 | 0.29% | 41534.80 | 41654.19 | 0.23% |
| 173kB | 41580.00 | 41662.18 | 0.20% | 41574.00 | 41658.12 | 0.20% | 41547.20 | 41630.45 | 0.16% |
| 217kB | 41520.00 | 41592.62 | 0.17% | 41500.00 | 41573.94 | 0.18% | 41116.40 | 41189.09 | 0.14% |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 2738kB, 5144kB, 7550kB, 9956kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 2738kB and so on.



![westmere_L3_load](./images/accuracy/westmere/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 2738kB | 14027.00 | 14092.16 | 0.46% | 14019.00 | 14096.75 | 0.55% | 14019.20 | 14090.21 | 0.40% |
| 5144kB | 14033.00 | 14094.93 | 0.44% | 13999.00 | 14064.42 | 0.47% | 14025.20 | 14088.86 | 0.36% |
| 7550kB | 13990.00 | 14051.08 | 0.44% | 13462.00 | 13536.54 | 0.55% | 13715.20 | 13782.87 | 0.41% |
| 9956kB | 13529.00 | 13602.24 | 0.54% | 13082.00 | 13166.53 | 0.65% | 13168.40 | 13248.57 | 0.49% |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 2738kB, 5144kB, 7550kB, 9956kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 2738kB and so on.



![westmere_L3_triad](./images/accuracy/westmere/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 2738kB | 26570.69 | 28392.92 | 6.86% | 26584.02 | 28426.87 | 6.93% | 26572.56 | 28406.17 | 5.51% |
| 5144kB | 26536.03 | 28379.31 | 6.95% | 26533.37 | 28387.30 | 6.99% | 26535.50 | 28383.44 | 5.57% |
| 7550kB | 25169.71 | 26598.60 | 5.68% | 25029.74 | 26561.33 | 6.12% | 25042.54 | 26527.75 | 4.71% |
| 9956kB | 23103.56 | 24029.92 | 4.01% | 24515.20 | 25772.51 | 5.13% | 23610.63 | 24711.48 | 3.77% |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 2738kB, 5144kB, 7550kB, 9956kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 2738kB and so on.



![westmere_L3_copy](./images/accuracy/westmere/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 2738kB | 27610.50 | 29464.67 | 6.72% | 27510.00 | 29378.09 | 6.79% | 27577.50 | 29441.55 | 5.40% |
| 5144kB | 27562.50 | 29421.71 | 6.75% | 27501.00 | 29360.45 | 6.76% | 27550.50 | 29411.55 | 5.40% |
| 7550kB | 25932.00 | 27546.02 | 6.22% | 25968.00 | 27718.90 | 6.74% | 25901.10 | 27561.02 | 5.18% |
| 9956kB | 23521.50 | 24762.60 | 5.28% | 25872.00 | 27490.35 | 6.26% | 24351.90 | 25707.90 | 4.58% |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 2738kB, 5144kB, 7550kB, 9956kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 2738kB and so on.



![westmere_L3_stream](./images/accuracy/westmere/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 2738kB | 24059.32 | 27303.89 | 13.49% | 24072.65 | 27325.11 | 13.51% | 24066.78 | 27315.00 | 10.80% |
| 5144kB | 24351.24 | 27769.69 | 14.04% | 24355.24 | 27781.28 | 14.07% | 24352.84 | 27774.58 | 11.24% |
| 7550kB | 22903.61 | 25655.27 | 12.01% | 23792.72 | 26977.03 | 13.38% | 23509.32 | 26540.35 | 10.29% |
| 9956kB | 21270.68 | 23459.20 | 10.29% | 22483.71 | 25156.49 | 11.89% | 22228.84 | 24764.69 | 9.09% |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 2738kB, 5144kB, 7550kB, 9956kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 2738kB and so on.



![westmere_L3_store](./images/accuracy/westmere/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 2738kB | 34532.00 | 31813.60 | -7.87% | 34548.00 | 31825.68 | -7.88% | 34546.00 | 31824.59 | 6.30% |
| 5144kB | 34552.00 | 31822.13 | -7.90% | 34566.00 | 31831.70 | -7.91% | 34544.80 | 31814.31 | 6.32% |
| 7550kB | 31436.00 | 29178.58 | -7.18% | 32718.00 | 30289.45 | -7.42% | 32012.00 | 29680.17 | 5.85% |
| 9956kB | 29782.00 | 27717.70 | -6.93% | 30422.00 | 28277.19 | -7.05% | 29416.00 | 27410.16 | 5.57% |


### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 223231kB and so on.



![westmere_MEM_load](./images/accuracy/westmere/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 10479.00 | 10515.81 | 0.35% | 10473.00 | 10511.97 | 0.37% | 10468.20 | 10506.04 | 0.32% |
| 430488kB | 10479.00 | 10515.34 | 0.35% | 10476.00 | 10514.17 | 0.36% | 10476.80 | 10513.87 | 0.32% |
| 637745kB | 10479.00 | 10515.12 | 0.34% | 10470.00 | 10510.16 | 0.38% | 10474.50 | 10512.08 | 0.32% |
| 845002kB | 10484.00 | 10520.28 | 0.35% | 10482.00 | 10519.85 | 0.36% | 10478.30 | 10515.18 | 0.32% |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 223231kB and so on.



![westmere_MEM_triad](./images/accuracy/westmere/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 11163.75 | 11193.34 | 0.27% | 11196.25 | 11229.94 | 0.30% | 11201.00 | 11231.63 | 0.25% |
| 430488kB | 11181.25 | 11211.48 | 0.27% | 11141.25 | 11173.47 | 0.29% | 11126.38 | 11157.23 | 0.25% |
| 637745kB | 11161.25 | 11191.09 | 0.27% | 11172.50 | 11204.23 | 0.28% | 11166.12 | 11197.28 | 0.25% |
| 845002kB | 11248.75 | 11276.62 | 0.25% | 11163.75 | 11195.26 | 0.28% | 11208.88 | 11238.02 | 0.23% |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 223231kB and so on.



![westmere_MEM_copy](./images/accuracy/westmere/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 12259.50 | 12278.54 | 0.16% | 12277.50 | 12299.65 | 0.18% | 12267.00 | 12287.40 | 0.15% |
| 430488kB | 12274.50 | 12294.66 | 0.16% | 12075.00 | 12096.38 | 0.18% | 12161.10 | 12181.87 | 0.15% |
| 637745kB | 12265.50 | 12285.76 | 0.17% | 12322.50 | 12345.95 | 0.19% | 12285.45 | 12307.02 | 0.16% |
| 845002kB | 12277.50 | 12296.68 | 0.16% | 12228.00 | 12250.50 | 0.18% | 12240.45 | 12260.79 | 0.15% |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 223231kB and so on.



![westmere_MEM_stream](./images/accuracy/westmere/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 11462.38 | 11490.21 | 0.24% | 11391.72 | 11421.93 | 0.27% | 11433.18 | 11462.19 | 0.23% |
| 430488kB | 11558.38 | 11587.37 | 0.25% | 11602.38 | 11633.23 | 0.27% | 11611.98 | 11642.03 | 0.23% |
| 637745kB | 11774.37 | 11804.11 | 0.25% | 11702.37 | 11733.76 | 0.27% | 11716.77 | 11747.34 | 0.23% |
| 845002kB | 11563.71 | 11591.57 | 0.24% | 11531.71 | 11560.32 | 0.25% | 11567.58 | 11595.82 | 0.22% |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 223231kB and so on.



![westmere_MEM_store](./images/accuracy/westmere/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00. The table entries for BENCH and LIKWID have the unit 'MByte/s'

| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 13692.00 | 13716.81 | 0.18% | 13658.00 | 13684.44 | 0.19% | 13645.40 | 13670.86 | 0.17% |
| 430488kB | 13368.00 | 13391.86 | 0.18% | 13434.00 | 13459.52 | 0.19% | 13411.40 | 13436.35 | 0.17% |
| 637745kB | 13204.00 | 13227.17 | 0.18% | 13114.00 | 13140.46 | 0.20% | 13155.60 | 13180.27 | 0.17% |
| 845002kB | 12920.00 | 12942.66 | 0.18% | 12922.00 | 12946.63 | 0.19% | 12938.00 | 12961.65 | 0.16% |


### Verification of Group UOPS_RETIRED_ANY

#### Verification of Group UOPS_RETIRED_ANY with Test triad


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_UOPS_RETIRED_ANY_triad](./images/accuracy/westmere/UOPS_RETIRED_ANY_triad.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 2040470640.00 | 2041100000.00 | 0.03% | 2040470640.00 | 2041111000.00 | 0.03% | 2040470640.00 | 2041104000.00 | 0.02% |
| 430488kB | 2017912200.00 | 2018526000.00 | 0.03% | 2017912200.00 | 2018544000.00 | 0.03% | 2017912200.00 | 2018537200.00 | 0.02% |
| 637745kB | 1943128980.00 | 1943723000.00 | 0.03% | 1943128980.00 | 1943739000.00 | 0.03% | 1943128980.00 | 1943729600.00 | 0.02% |
| 845002kB | 1980473400.00 | 1981080000.00 | 0.03% | 1980473400.00 | 1981104000.00 | 0.03% | 1980473400.00 | 1981086800.00 | 0.02% |


#### Verification of Group UOPS_RETIRED_ANY with Test daxpy


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_UOPS_RETIRED_ANY_daxpy](./images/accuracy/westmere/UOPS_RETIRED_ANY_daxpy.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 3174065440.00 | 3174664000.00 | 0.02% | 3174065440.00 | 3174677000.00 | 0.02% | 3137790406.40 | 3138388000.00 | 0.02% |
| 430488kB | 2973057750.00 | 2973617000.00 | 0.02% | 2973057750.00 | 2973634000.00 | 0.02% | 2973057750.00 | 2973625600.00 | 0.02% |
| 637745kB | 2849922790.00 | 2850448000.00 | 0.02% | 3109006680.00 | 3109610000.00 | 0.02% | 3057189902.00 | 3057764400.00 | 0.02% |
| 845002kB | 3432820560.00 | 3433464000.00 | 0.02% | 3432820560.00 | 3433486000.00 | 0.02% | 3432820560.00 | 3433476800.00 | 0.02% |


#### Verification of Group UOPS_RETIRED_ANY with Test ddot


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_UOPS_RETIRED_ANY_ddot](./images/accuracy/westmere/UOPS_RETIRED_ANY_ddot.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 3013618176.00 | 3014174000.00 | 0.02% | 3013618176.00 | 3014181000.00 | 0.02% | 3013618176.00 | 3014179200.00 | 0.01% |
| 430488kB | 3026868750.00 | 3027433000.00 | 0.02% | 3026868750.00 | 3027439000.00 | 0.02% | 3026868750.00 | 3027437000.00 | 0.01% |
| 637745kB | 3049218090.00 | 3049776000.00 | 0.02% | 3049218090.00 | 3049791000.00 | 0.02% | 3049218090.00 | 3049783800.00 | 0.01% |
| 845002kB | 2851881696.00 | 2852413000.00 | 0.02% | 2851881696.00 | 2852431000.00 | 0.02% | 2851881696.00 | 2852424200.00 | 0.02% |


#### Verification of Group UOPS_RETIRED_ANY with Test stream


Benchmark performed with data sizes: 223231kB, 430488kB, 637745kB, 845002kB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 223231kB and so on.



![westmere_UOPS_RETIRED_ANY_stream](./images/accuracy/westmere/UOPS_RETIRED_ANY_stream.jpg)


| Variant | BENCH (Min) | LIKWID (Min) | Error (Min) | BENCH (Max) | LIKWID (Max) | Error (Max) | BENCH (Avg) | LIKWID (Avg) | Error (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 223231kB | 2236959764.00 | 2237562000.00 | 0.03% | 2236959764.00 | 2237574000.00 | 0.03% | 2249051438.40 | 2249666800.00 | 0.02% |
| 430488kB | 2215219500.00 | 2215796000.00 | 0.03% | 2215219500.00 | 2215804000.00 | 0.03% | 2215219500.00 | 2215801800.00 | 0.02% |
| 637745kB | 2245393826.00 | 2245977000.00 | 0.03% | 2245393826.00 | 2245989000.00 | 0.03% | 2245393826.00 | 2245981600.00 | 0.02% |
| 845002kB | 2288547040.00 | 2289160000.00 | 0.03% | 2288547040.00 | 2289167000.00 | 0.03% | 2288547040.00 | 2289165200.00 | 0.02% |


