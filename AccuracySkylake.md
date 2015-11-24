# Accuracy Tests for Intel Skylake processor

## Hardware description
CPU name: Intel(R) Core(TM) i5-6500 CPU @ 3.20GHz<br>
CPU stepping: 3<br>
Sockets: 1<br>
Cores per socket: 4<br>
Threads per core: 1<br>
Total number of processing units: 4<br>

## Available verification tests
Not all performance groups can be tested for accuracy. We don't have a test application for each performance group. Here only the groups are listed that can be verified. Each group is followed by the low-level benchmarks that are performed for comparison.

| Group | Tests |
|-------|-------|
| BRANCH | load, triad, copy, store, stream |
| INST_RETIRED_ANY | load, daxpy, stream, ddot, triad, copy, store |
| DATA | triad, copy, stream, store |
| FLOPS_AVX | sum_avx, triad_avx, stream_avx, daxpy_avx, ddot_avx |
| FLOPS_DP | triad_sse, stream_sse, daxpy_avx, stream, sum_sse, sum, sum_avx, ddot_sse, triad_avx, stream_avx, ddot, daxpy_sse, triad, daxpy, ddot_avx |
| FLOPS_SP | triad_sp_sse, sum_sp_sse, sum_sp, ddot_sp_avx, triad_sp, daxpy_sp, ddot_sp_sse, stream_sp_sse, ddot_sp, stream_sp, sum_sp_avx, triad_sp_avx, daxpy_sp_avx, daxpy_sp_sse, stream_sp_avx |
| L2 | load, copy, stream, ddot, triad, daxpy, store |
| L3 | load, copy, stream, ddot, triad, daxpy, store |
| UOPS_RETIRED_ANY | triad, daxpy, ddot, stream |



