# Accuracy Tests for Intel Core Haswell processor

## Hardware description
CPU name: Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz<br>
CPU stepping: 3<br>
Sockets: 1<br>
Cores per socket: 4<br>
Threads per core: 2<br>
Total number of processing units: 8<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.<br>

| Group | Tests |
|-------|-------|
| MEM | load, triad, copy, stream, store |
| L2 | load, triad, copy, stream, store |
| L3 | load, triad, copy, stream, store |

For each varification group, the tests are performed twice. Once in a plain manner without measuring but calculating and scaling the resulting values and once through an instumented code with LIKWID.<br>

### Verification of Group MEM

#### Verification of Group MEM with Test load


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>


![haswellEP_MEM_load](./images/accuracy/haswellEP/MEM_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 81828 | 6 | 82010 | 11 | 81972 | 7 |
| 128kB | 46592 | 6 | 53697 | 7 | 52307 | 6 |
| 2MB | 30125 | 6 | 30173 | 6 | 30140 | 6 |
| 1GB | 11108 | 11123 | 11379 | 11355 | 11174 | 11216 |


#### Verification of Group MEM with Test triad


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>


![haswellEP_MEM_triad](./images/accuracy/haswellEP/MEM_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 126095 | 6 | 126710 | 9 | 126609 | 7 |
| 128kB | 71085 | 6 | 71972 | 6 | 71720 | 6 |
| 2MB | 37021 | 6 | 37141 | 7 | 37110 | 6 |
| 1GB | 16706 | 16780 | 16855 | 17051 | 16783 | 16904 |


#### Verification of Group MEM with Test copy


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>


![haswellEP_MEM_copy](./images/accuracy/haswellEP/MEM_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 153075 | 6 | 153327 | 6 | 153221 | 6 |
| 128kB | 74731 | 6 | 77725 | 10 | 76587 | 7 |
| 2MB | 37753 | 6 | 38758 | 17193 | 38146 | 1725 |
| 1GB | 17128 | 17048 | 17505 | 17522 | 17312 | 17229 |


#### Verification of Group MEM with Test stream


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>


![haswellEP_MEM_stream](./images/accuracy/haswellEP/MEM_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 135187 | 6 | 135313 | 6 | 135252 | 6 |
| 128kB | 70376 | 6 | 83075 | 7 | 79392 | 6 |
| 2MB | 37561 | 6 | 38172 | 16820 | 37761 | 1688 |
| 1GB | 16779 | 16810 | 17112 | 17183 | 16891 | 16967 |


#### Verification of Group MEM with Test store


Benchmark performed with data sizes: 24kB, 128kB, 2MB, 1GB.

Each data size is tested 10 times, hence the first 10 entries on the x-axis correspond to the 10 runs for the first data size of 24kB and so on.<br>


![haswellEP_MEM_store](./images/accuracy/haswellEP/MEM_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 24kB | 103784 | 6 | 103872 | 9 | 103828 | 7 |
| 128kB | 66756 | 6 | 67606 | 7 | 67320 | 6 |
| 2MB | 37286 | 6 | 39700 | 16684 | 37632 | 1674 |
| 1GB | 16678 | 16703 | 17156 | 17086 | 16820 | 16824 |


### Verification of Group L2

#### Verification of Group L2 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L2_load](./images/accuracy/haswellEP/L2_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 79632 | 0 | 79707 | 0 | 79675 | 0 |
| 1MB | 30089 | 30121 | 30124 | 31331 | 30109 | 30990 |
| 4MB | 30229 | 31484 | 30239 | 31509 | 30234 | 31497 |
| 1GB | 11115 | 11008 | 11366 | 11342 | 11168 | 11162 |


#### Verification of Group L2 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L2_triad](./images/accuracy/haswellEP/L2_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.25.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 123431 | 0 | 123505 | 0 | 123487 | 0 |
| 1MB | 37067 | 37125 | 37102 | 37466 | 37086 | 37307 |
| 4MB | 37097 | 16806 | 37132 | 37502 | 37116 | 33264 |
| 1GB | 16807 | 16786 | 16941 | 16921 | 16870 | 16826 |


#### Verification of Group L2 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L2_copy](./images/accuracy/haswellEP/L2_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 148123 | 0 | 148279 | 0 | 148206 | 0 |
| 1MB | 37719 | 36759 | 37806 | 37802 | 37747 | 37584 |
| 4MB | 37761 | 36788 | 37770 | 38293 | 37765 | 37758 |
| 1GB | 17166 | 16796 | 17317 | 17408 | 17227 | 17129 |


#### Verification of Group L2 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L2_stream](./images/accuracy/haswellEP/L2_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 130455 | 0 | 130598 | 0 | 130538 | 0 |
| 1MB | 37556 | 36730 | 37668 | 37816 | 37616 | 37373 |
| 4MB | 37607 | 36732 | 37647 | 37980 | 37629 | 37642 |
| 1GB | 16788 | 16817 | 16848 | 17055 | 16807 | 16902 |


#### Verification of Group L2 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L2_store](./images/accuracy/haswellEP/L2_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 102614 | 0 | 103260 | 36343 | 103097 | 7268 |
| 1MB | 37290 | 35880 | 37368 | 39629 | 37314 | 37763 |
| 4MB | 37242 | 16606 | 37270 | 39603 | 37250 | 33595 |
| 1GB | 16488 | 16841 | 17098 | 16968 | 16738 | 16891 |


### Verification of Group L3

#### Verification of Group L3 with Test load


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L3_load](./images/accuracy/haswellEP/L3_load.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 79680 | 0 | 79713 | 0 | 79698 | 0 |
| 1MB | 30065 | 30102 | 31067 | 31368 | 30283 | 30908 |
| 4MB | 30152 | 29769 | 31231 | 31475 | 30613 | 31031 |
| 1GB | 11111 | 11010 | 11349 | 11379 | 11162 | 11156 |


#### Verification of Group L3 with Test triad


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L3_triad](./images/accuracy/haswellEP/L3_triad.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 131616 | 0 | 131713 | 0 | 131643 | 0 |
| 1MB | 39556 | 34672 | 39970 | 35130 | 39649 | 34940 |
| 4MB | 39543 | 33394 | 40000 | 34962 | 39812 | 34556 |
| 1GB | 17812 | 16268 | 17987 | 16575 | 17872 | 16406 |


#### Verification of Group L3 with Test copy


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L3_copy](./images/accuracy/haswellEP/L3_copy.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.50.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 148099 | 0 | 148327 | 0 | 148190 | 0 |
| 1MB | 37716 | 33809 | 38680 | 34848 | 37932 | 34585 |
| 4MB | 37759 | 33795 | 38772 | 34980 | 38165 | 34447 |
| 1GB | 17130 | 16088 | 17452 | 16477 | 17235 | 16288 |


#### Verification of Group L3 with Test stream


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L3_stream](./images/accuracy/haswellEP/L3_stream.jpg)

The table contains the values after scaling the original values up using the scaling factor 1.33.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 130460 | 0 | 130539 | 0 | 130485 | 0 |
| 1MB | 37595 | 33744 | 37949 | 35230 | 37696 | 34417 |
| 4MB | 37610 | 34307 | 38103 | 35399 | 37810 | 34946 |
| 1GB | 16785 | 16331 | 17031 | 16534 | 16838 | 16400 |


#### Verification of Group L3 with Test store


Benchmark performed with data sizes: 12kB, 1MB, 4MB, 1GB.

Each data size is tested 5 times, hence the first 5 entries on the x-axis correspond to the 5 runs for the first data size of 12kB and so on.<br>


![haswellEP_L3_store](./images/accuracy/haswellEP/L3_store.jpg)

The table contains the values after scaling the original values up using the scaling factor 2.00.

| Variant | BENCH (Min) | LIKWID (Min) | BENCH (Max) | LIKWID (Max) | BENCH (Avg) | LIKWID (Avg) |
| ------- | ------- | ------- | ------- | ------- | ------- | ------- |
| 12kB | 103148 | 0 | 103248 | 0 | 103200 | 0 |
| 1MB | 37272 | 30205 | 37332 | 32832 | 37306 | 31165 |
| 4MB | 37236 | 15609 | 37328 | 34986 | 37276 | 28081 |
| 1GB | 16662 | 15394 | 16776 | 15600 | 16704 | 15517 |
