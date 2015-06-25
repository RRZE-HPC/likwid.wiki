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

For each varification group, the tests are performed twice. Once in a plain manner without measuring but calculating and scaling the resulting values and once through an instumented code with LIKWID.<br>


## Information about the pictures
For memory bandwidth accuracy tests, the result of likwid-bench needs to be scaled to represent the real values. The reason is traffic caused by write-allocates (the store operation on a cache line that is not present at the L1 cache must be loaded first before the store operation can complete). In these cases, the figures contain three curves, the original output of likwid-bench, the scaled version and the derived metrics of likwid-perfctr measurements.

### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 56678 | 6 | 56705 | 7 | 56693 | 6 |
| 128kB | 37814 | 6 | 38305 | 6 | 38096 | 6 |
| 2MB | 25547 | 6 | 25862 | 7 | 25584 | 6 |
| 1GB | 10359 | 10378 | 10606 | 10626 | 10389 | 10409 |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 88732 | 6 | 88778 | 7 | 88761 | 6 |
| 128kB | 50090 | 6 | 50303 | 6 | 50189 | 6 |
| 2MB | 30570 | 6 | 30853 | 6 | 30616 | 6 |
| 1GB | 14288 | 14304 | 14508 | 14524 | 14353 | 14371 |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 106785 | 6 | 106846 | 6 | 106826 | 6 |
| 128kB | 53947 | 6 | 54694 | 7 | 54422 | 6 |
| 2MB | 31233 | 6 | 31278 | 6 | 31260 | 6 |
| 1GB | 14739 | 14757 | 15009 | 15028 | 14818 | 14838 |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 12kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 12kB and so on.



![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 55879 | 6 | 90979 | 15 | 87452 | 7 |
| 128kB | 30635 | 6 | 57241 | 7 | 53393 | 6 |
| 2MB | 14415 | 6 | 30969 | 14467 | 29036 | 1453 |
| 1GB | 14366 | 14422 | 14556 | 14607 | 14437 | 14489 |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.



![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 72468 | 6 | 72498 | 7 | 72483 | 6 |
| 128kB | 33058 | 6 | 48166 | 8 | 46592 | 6 |
| 2MB | 14632 | 6 | 33098 | 14944 | 29419 | 2964 |
| 1GB | 14640 | 14658 | 14852 | 14871 | 14709 | 14728 |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 54924 | 0 | 55538 | 0 | 55063 | 0 |
| 1MB | 25518 | 25541 | 25542 | 25564 | 25528 | 25551 |
| 4MB | 25720 | 25730 | 25843 | 25852 | 25745 | 25755 |
| 1GB | 10359 | 10363 | 10496 | 10500 | 10409 | 10414 |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 30595 | 0 | 86025 | 30658 | 74920 | 6132 |
| 1MB | 30580 | 30643 | 30871 | 30943 | 30699 | 30765 |
| 4MB | 14548 | 14566 | 30607 | 30666 | 27382 | 27434 |
| 1GB | 14292 | 14309 | 14396 | 14415 | 14339 | 14357 |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103797 | 0 | 103875 | 0 | 103835 | 0 |
| 1MB | 30562 | 30576 | 31248 | 31265 | 30715 | 30730 |
| 4MB | 14797 | 14801 | 30583 | 30596 | 27422 | 27434 |
| 1GB | 14962 | 14966 | 15232 | 15237 | 15033 | 15038 |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 90968 | 0 | 91013 | 0 | 91002 | 0 |
| 1MB | 30539 | 30649 | 30894 | 31012 | 30634 | 30748 |
| 4MB | 14393 | 14437 | 30571 | 30690 | 20897 | 20971 |
| 1GB | 14386 | 14431 | 14386 | 14431 | 14386 | 14431 |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 72134 | 0 | 72154 | 0 | 72143 | 0 |
| 1MB | 30644 | 30655 | 30676 | 30687 | 30657 | 30669 |
| 4MB | 30618 | 30623 | 30646 | 30652 | 30630 | 30636 |
| 1GB | 14858 | 14858 | 14932 | 14933 | 14885 | 14886 |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 54929 | 0 | 55538 | 0 | 55410 | 0 |
| 1MB | 25513 | 25556 | 26238 | 26282 | 25671 | 25714 |
| 4MB | 25719 | 25727 | 25729 | 25737 | 25723 | 25732 |
| 1GB | 10363 | 10306 | 10509 | 10462 | 10393 | 10338 |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 91689 | 0 | 91747 | 0 | 91730 | 0 |
| 1MB | 32598 | 28022 | 32641 | 28134 | 32619 | 28089 |
| 4MB | 32625 | 28059 | 32642 | 28237 | 32631 | 28125 |
| 1GB | 15280 | 13822 | 15492 | 14024 | 15345 | 13882 |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103800 | 0 | 103855 | 0 | 103833 | 0 |
| 1MB | 30558 | 27762 | 31225 | 29462 | 30705 | 28226 |
| 4MB | 30579 | 27742 | 30624 | 27985 | 30599 | 27836 |
| 1GB | 14964 | 14102 | 15219 | 14391 | 15045 | 14194 |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 90961 | 0 | 91017 | 0 | 91001 | 0 |
| 1MB | 30546 | 28101 | 30584 | 28338 | 30571 | 28199 |
| 4MB | 14623 | 14065 | 30938 | 29313 | 27554 | 25896 |
| 1GB | 14369 | 13724 | 14538 | 13912 | 14419 | 13778 |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.



![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 72142 | 0 | 72168 | 0 | 72153 | 0 |
| 1MB | 30672 | 26048 | 33036 | 32622 | 31151 | 27383 |
| 4MB | 30634 | 25982 | 30646 | 26001 | 30637 | 25992 |
| 1GB | 14862 | 13494 | 14904 | 13539 | 14880 | 13514 |
