
# likwid-perfctr: Measuring application using the hardware performance counters

While there are already a bunch of tools around to measure hardware performance counters, a lightweight command line tool for simple end-to-end measurements was still missing. The Linux MSR module, providing an interface to access model specific registers from user space, allows us to read out hardware performance counters with an unmodified Linux kernel. Moreover, recent Intel systems provide Uncore hardware counter through PCI interfaces.

`likwid-perfctr` supports the following modes:

 - **wrapper mode**: Use `likwid-perfctr` as a wrapper to your application. You can measure without altering your code.
 - **stethoscope mode**: Measure performance counters for a variable time duration independent of any code running.
 - **timeline mode**: Output performance metric in specified frequency (can be ms or s)
 - **marker API**: Only measure regions in your code, still `likwid-perfctr` controls what to measure.

There are pre-configured event sets, called performance groups, with useful pre-selected event sets and derived metrics. Alternatively, you can specify a custom event set. In a single event set, you can measure as many events as there are physical counters on a given CPU respectively socket. See in the architecture specific pages for more details. `likwid-perfctr` will validate at startup if an event can be measured
on a configured counter.

Because likwid-perfctr performs simple end-to-end measurements and does not know anything about the code which gets executed, it is crucial to pin your application. The relation between the measurement and your code is solely through pinning. As LIKWID works in user-space there is no possibility to measure only a single process, LIKWID always measures CPUs or sockets. `likwid-perfctr` has all pinning functionality of [[likwid-pin|likwid-pin]] builtin. You need no additional tool for the pinning. Still you can control affinity yourself if you prefer.

`likwid-perfctr`'s performance groups are simple text files and can be easily changed or extended. It is simple to create your own performance groups with custom derived metrics. In contrast to previous versions of LIKWID, no recompilation is needed anymore after changing a performance group.

## Supported architectures

For architecture specific information for `likwid-perfctr` about available counters and related counter options click on the architecture links below.

### Intel:

 - P6 processors : Pentium 2, Pentium 3 (deprecated)
 - [[Pentium M|PentiumM]] : Banias, Dothan (deprecated)
 - [[Core2|Core2]] : 65nm Dual Core, 45nm Dual and Quad Core
 - [[Nehalem|Nehalem]] : Full support for Uncore.
 - [[NehalemEX|NehalemEX]] : Full support for Uncore.
 - [[Westmere|Westmere]] : Full support for Uncore.
 - [[WestmereEX|WestmereEX]] : Full support for Uncore.
 - [[Silvermont|Silvermont]] : Support for energy counters.
 - [[SandyBridge|Sandy-Bridge]] : Support for energy counters.
 - [[SandyBridge EP/EN|Sandy-Bridge-EP]] :  Support for energy counters. Full support for Uncore.
 - [[IvyBridge|Ivy-Bridge]] : Support for energy counters.
 - [[IvyBridge EP/EN/EX|Ivy-Bridge-EP]] : Support for energy counters. Full support for Uncore.
 - [[Haswell|Haswell]] : Support for energy counters.
 - [[Haswell EP/EN/EX|Haswell-EP]] : Support for energy counters. Full support for Uncore.
 - [[Broadwell|Broadwell]] : Support for energy counters.
 - [[Broadwell Xeon D|BroadwellD]] : Support for energy counters. Full support for Uncore.
 - [[Broadwell Xeon EP|BroadwellEP]] : Suppoer for energy counters. No Uncore support.
 - [[Skylake|Skylake]] : Support for energy counters.
 - [[Intel Xeon Phi|KNC]] : Intel Xeon Phi KNC

### AMD:

 - [[K8|K8]] : All variants
 - [[K10|K10]] : Barcelona, Shanghai, Istanbul and MagnyCours
 - [[Interlagos|Interlagos]] : Full support including NorthBridge counters
 - [[Kabini|Kabini]] : Full support including L2 and NorthBridge counters

## Prerequisites

The following prerequisites must be met:

 - The MSR module must be loaded (or compiled into the kernel) and the user must have read/write access to the /dev/cpu/\*/msr files
 - For the Uncore support in newer Intel processor, you must use the provided [[likwid-accessD|likwid-accessD]] with setuid root setup.
 - For recent kernels you have to additionally set the capability for [[likwid-accessD|likwid-accessD]] to allow to access the msr device files.

If the MSR module is not compiled into the kernel right away, you have to load it manually. Execute as root:
```
# modprobe msr
```

If you want to use `likwid-perfctr` from user space you have to set according rights on the device files on the /dev/cpu/\*/msr files. You can also introduce a special group which is allowed to read and write to the device
files.

To set the basic rights for everyone, execute as root :
```
# chmod o+rw /dev/cpu/*/msr
```

See also the file `INSTALL` for further details. In security sensitive areas, as on multi user systems or HPC clusters the uncontrolled access to all MSR registers is a security problem. For solutions to this issue have a look at [[Build]] and [[likwid-accessD]].

## Options

```
-h, --help		 Help message
-v, --version		 Version information
-V, --verbose <level>	 Verbose output, 0 (only errors), 1 (info), 2 (details), 3 (developer)
-c <list>		 Processor ids to measure (required), e.g. 1,2-4,8
-C <list>		 Processor ids to pin threads and measure, e.g. 1,2-4,8
			 For information about the <list> syntax, see likwid-pin
-g, --group <string>	 Performance group or custom event set string
-H			 Get group help (together with -g switch)
-s, --skip <hex>	 Bitmask with threads to skip
-M <0|1>		 Set how MSR registers are accessed, 0=direct, 1=accessDaemon
-a			 List available performance groups
-e			 List available events and counter registers
-E <string>              List available events and corresponding counters that match <string> (case-insensitive)
-i, --info		 Print CPU info
-T <time>		 Switch eventsets with given frequency
Modes:
-S <time>		 Stethoscope mode with duration in s, ms or us, e.g 20ms
-t <time>		 Timeline mode with frequency in s, ms or us, e.g. 300ms
-m, --marker		 Use Marker API inside code
Output options:
-o, --output <file>	 Store output to file. (Optional: Apply text filter according to filename suffix)
-O			 Output easily parseable CSV instead of fancy tables

```

## Basic Usage (Wrapper mode)

Output help text with 
```
$ likwid-perfctr -h
```

There are two required flags: -c to configure for which cores the counters should be measured and -g to specify which group or event set you want to measure. The core id list is a comma separated list which can also contain ranges, e.g `1,2,4-7`. This list can be specified in all variants supported by [[likwid-pin|likwid-pin]], from physical processor ids to different logical variants. To figure out the thread
and cache topology you can use [[likwid-topology|likwid-topology]]. As `likwid-perfctr` measures processors and has no knowledge about your process or threads, you have to ensure that your code you want to measure really runs on the processors you sense with `likwid-perfctr`. `likwid-perfctr` includes all functionality of [[likwid-pin|likwid-pin]] for pinning a threaded application. Alternatively you can also care yourself for the pinning with another tool or from within the code.

For gathering information about hardware performance capabilities and
performance groups use the `-a`, `-g` and `-H` switches.

Print all supported groups on a processor to stdout:
```
$ likwid-perfctr -a
```

To get a list with all supported counter registers and events, call:
```
$ likwid-perfctr -e | less
```

To get a list with all supported events and corresponding counter registers that match a string (case insensitive), call:
```
$ likwid-perfctr -E <string>
```

A help text explaining a specific event group can be requested with `-H` together with the `-g` switch:
```
$ likwid-perfctr -H -g MEM
```
This prints the text below `LONG` in the performance group file. For custom performance groups, it is recommended to add a describing text and the formulas of the derived metrics.

To use likwid-perfctr for a serial application execute, e.g.:
```
$ likwid-perfctr  -C S1:0  -g FLOPS_DP  ./a.out
```

This will pin the application to the first core (index `0`) on socket one (`S1`) and measure the performance group `FLOPS_DP` on this core. A explanation for the CPU string notation can be found on the page [[likwid-pin|likwid-pin]]. The output for the serial application looks like this:
```
--------------------------------------------------------------------------------
CPU name:	Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
CPU type:	Intel Xeon IvyBridge EN/EP/EX processor
CPU clock:	3.00 GHz
--------------------------------------------------------------------------------
YOUR PROGRAM OUTPUT
--------------------------------------------------------------------------------
Group 1:
+--------------------------------------+---------+--------------+
|                 Event                | Counter |    Core 10   | 
+--------------------------------------+---------+--------------+
|           INSTR_RETIRED_ANY          |  FIXC0  | 226155663106 | 
|         CPU_CLK_UNHALTED_CORE        |  FIXC1  | 111623386867 | 
|         CPU_CLK_UNHALTED_REF         |  FIXC2  |  93068134830 | 
| FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE |   PMC0  |  53284091429 | 
| FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE |   PMC1  |   40162554   | 
|       SIMD_FP_256_PACKED_DOUBLE      |   PMC2  |       0      | 
+--------------------------------------+---------+--------------+

+----------------------+--------------+
|        Metric        |    Core 10   | 
+----------------------+--------------+
|  Runtime (RDTSC) [s] | 3.646340e+01 | 
| Runtime unhalted [s] | 3.721020e+01 | 
|      Clock [MHz]     | 3.597886e+03 | 
|          CPI         | 4.935688e-01 | 
|       MFlops/s       | 2.923708e+03 | 
|     AVX MFlops/s     |       0      | 
|    Packed MUOPS/s    | 1.461303e+03 | 
|    Scalar MUOPS/s    | 1.101448e+00 | 
+----------------------+--------------+
```

The output will always consist of a table with the raw event counts and another table with derived metrics. The columns are the processor ids measured. If you measure more than one core, there is another table with statistical data like sum, minimum, maximum and average of all measured cores.

In general, the events have the same naming as in the official processor manuals (substituted "." by "_"). The
relevant manuals are the [Intel Software Development Manual 3B Appendix A](http://www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html) and for AMD the [BIOS and Kernel Developers Guides (BKDG)](http://developer.amd.com/resources/documentation-articles/developer-guides-manuals/) of the appropriate processor. You can also have a look in the optimization manuals provided by the vendors for interesting event sets or at Intel's Performance monitoring database (https://download.01.org/perfmon/).
There are the `OFFCORE_RESPONSE` events on Intel systems that don't follow the Intel notation. You have to specify the bits for the filter registers yourself using the `OFFCORE_RESPONSE_0/1_OPTIONS` event with the event options `match0` (lower register part) and `match1` (higher register part).
LIKWID also introduces some events that cannot be found in the official documentation. They are commonly known events with pre-configured event options.

## Basic threaded usage

For threaded use nothing changes apart from the `-C` command line argument.
The application must be compiled with threading support. You do not need to set `OMP_NUM_THREADS` or `CILK_WORKERS`, this is done by `likwid-perfctr` according to the given CPU list. When the environment variables are already set, `likwid-perfctr` does not overwrite them.

```
$ likwid-perfctr  -C 0-3 -g FLOPS_DP  ./a.out
--------------------------------------------------------------------------------
CPU name:	Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
CPU type:	Intel Xeon IvyBridge EN/EP/EX processor
CPU clock:	3.00 GHz
--------------------------------------------------------------------------------
OUTPUT OF ./a.out
--------------------------------------------------------------------------------
Group 1:
+--------------------------------------+---------+-------------+-------------+-------------+-------------+
|                 Event                | Counter |    Core 0   |    Core 1   |    Core 2   |    Core 3   | 
+--------------------------------------+---------+-------------+-------------+-------------+-------------+
|           INSTR_RETIRED_ANY          |  FIXC0  | 99177069928 | 70451947636 | 42326942202 | 14201920182 | 
|         CPU_CLK_UNHALTED_CORE        |  FIXC1  | 52306090762 | 37846714266 | 23930257798 |  9270694610 | 
|         CPU_CLK_UNHALTED_REF         |  FIXC2  | 45559708260 | 33450426990 | 21440911530 |  8428027800 | 
| FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE |   PMC0  | 23238616063 | 16617179833 |  9974732701 |  3331912582 | 
| FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE |   PMC1  |   9873324   |   10179363  |   10176837  |   10302525  | 
|       SIMD_FP_256_PACKED_DOUBLE      |   PMC2  |      0      |      0      |      0      |      0      | 
+--------------------------------------+---------+-------------+-------------+-------------+-------------+

+-------------------------------------------+---------+--------------+-------------+-------------+----------------+
|                   Event                   | Counter |      Sum     |     Min     |     Max     |       Avg      | 
+-------------------------------------------+---------+--------------+-------------+-------------+----------------+
|           INSTR_RETIRED_ANY STAT          |  FIXC0  | 226157879948 | 14201920182 | 99177069928 |   56539469987  | 
|         CPU_CLK_UNHALTED_CORE STAT        |  FIXC1  | 123353757436 |  9270694610 | 52306090762 |   30838439359  | 
|         CPU_CLK_UNHALTED_REF STAT         |  FIXC2  | 108879074580 |  8428027800 | 45559708260 |   27219768645  | 
| FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE STAT |   PMC0  |  53162441179 |  3331912582 | 23238616063 | 13290610294.75 | 
| FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE STAT |   PMC1  |   40532049   |   9873324   |   10302525  |   10133012.25  | 
|       SIMD_FP_256_PACKED_DOUBLE STAT      |   PMC2  |       0      |      0      |      0      |        0       | 
+-------------------------------------------+---------+--------------+-------------+-------------+----------------+

+----------------------+--------------+--------------+--------------+--------------+
|        Metric        |    Core 0    |    Core 1    |    Core 2    |    Core 3    | 
+----------------------+--------------+--------------+--------------+--------------+
|  Runtime (RDTSC) [s] | 2.058771e+01 | 2.058771e+01 | 2.058771e+01 | 2.058771e+01 | 
| Runtime unhalted [s] | 1.743644e+01 | 1.261635e+01 | 7.977246e+00 | 3.090423e+00 | 
|      Clock [MHz]     | 3.444021e+03 | 3.394071e+03 | 3.348101e+03 | 3.299748e+03 | 
|          CPI         | 5.274010e-01 | 5.371990e-01 | 5.653670e-01 | 6.527775e-01 | 
|       MFlops/s       | 2.258003e+03 | 1.614776e+03 | 9.694932e+02 | 3.241802e+02 | 
|     AVX MFlops/s     |       0      |       0      |       0      |       0      | 
|    Packed MUOPS/s    | 1.128762e+03 | 8.071409e+02 | 4.844995e+02 | 1.618399e+02 | 
|    Scalar MUOPS/s    | 4.795738e-01 | 4.944389e-01 | 4.943162e-01 | 5.004212e-01 | 
+----------------------+--------------+--------------+--------------+--------------+

+---------------------------+-----------+-----------+-----------+-------------+
|           Metric          |    Sum    |    Min    |    Max    |     Avg     | 
+---------------------------+-----------+-----------+-----------+-------------+
|  Runtime (RDTSC) [s] STAT |  82.35084 |  20.58771 |  20.58771 |   20.58771  | 
| Runtime unhalted [s] STAT | 41.120459 |  3.090423 |  17.43644 | 10.28011475 | 
|      Clock [MHz] STAT     | 13485.941 |  3299.748 |  3444.021 |  3371.48525 | 
|          CPI STAT         | 2.2827445 |  0.527401 | 0.6527775 | 0.570686125 | 
|       MFlops/s STAT       | 5166.4524 |  324.1802 |  2258.003 |  1291.6131  | 
|     AVX MFlops/s STAT     |     0     |     0     |     0     |      0      | 
|    Packed MUOPS/s STAT    | 2582.2423 |  161.8399 |  1128.762 |  645.560575 | 
|    Scalar MUOPS/s STAT    | 1.9687501 | 0.4795738 | 0.5004212 | 0.492187525 | 
+---------------------------+-----------+-----------+-----------+-------------+
```

Please note that in previous versions of LIKWID you had to specify the threading implementation used. This is not necessary anymore. LIKWID uses a pinning library that overloads the call of `pthread_create`, the thread creation procedure used by many threading solutions (of course PThreads but also OpenMP, Cilk+, C++11 threads).

On newer processors there is one issue related to Uncore events. The Uncore counters measure per socket. Therefore `likwid-perfctr` has a socket lock which ensures that only one thread per socket starts the counters and only one thread per socket stops them. The first CPU initialized per socket gets and keeps the lock for the whole execution time. Be aware that in the statistics tables, the processors that haven't measured the Uncore event are included, so only the values MAX and SUM are usable.

## Using custom event sets

`likwid-perfctr` allows you to specify custom event sets. You can measure as many events in one event set as there are physical counters on an architecture. You specify the event set as a comma separated list of event/counter pairs. On Intel architectures, the fixed purpose events are added automatically to the event set if not already present. These fixed events are retired instructions (`INSTR_RETIRED_ANY:FIXC0`), clock cycles with the current frequency (`CPU_CLK_UNHALTED_CORE:FIXC1`) and clock cycles of the reference clock (`CPU_CLK_UNHALTED_REF:FIXC2`) while the CPU is running in unhalted state. 

This could look like:
```
$ likwid-perfctr -C 0-3 -g FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE:PMC0,FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE:PMC1 ./a.out

--------------------------------------------------------------------------------
CPU name:	Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
CPU type:	Intel Xeon IvyBridge EN/EP/EX processor
CPU clock:	3.00 GHz
--------------------------------------------------------------------------------
YOUR PROGRAM OUTPUT
--------------------------------------------------------------------------------
Group 1:
+--------------------------------------+---------+--------------+--------------+--------------+--------------+
|                 Event                | Counter |    Core 0    |    Core 1    |    Core 2    |    Core 3    | 
+--------------------------------------+---------+--------------+--------------+--------------+--------------+
|          Runtime (RDTSC) [s]         |   TSC   | 2.058991e+01 | 2.058991e+01 | 2.058991e+01 | 2.058991e+01 | 
|           INSTR_RETIRED_ANY          |  FIXC0  |  99177052283 |  70451946660 |  42327093707 |  14201949658 | 
|         CPU_CLK_UNHALTED_CORE        |  FIXC1  |  52549591060 |  37828491423 |  23914813640 |  9075382636  | 
|         CPU_CLK_UNHALTED_REF         |  FIXC2  |  45643583430 |  33342410670 |  21380293590 |  8250340590  | 
| FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE |   PMC0  |  23240920556 |  16616581676 |  9974859861  |  3342307010  | 
| FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE |   PMC1  |    9889323   |   10181092   |   10184277   |   10276947   | 
+--------------------------------------+---------+--------------+--------------+--------------+--------------+

+-------------------------------------------+---------+--------------+-------------+-------------+----------------+
|                   Event                   | Counter |      Sum     |     Min     |     Max     |       Avg      | 
+-------------------------------------------+---------+--------------+-------------+-------------+----------------+
|          Runtime (RDTSC) [s] STAT         |   TSC   |   82.35964   |   20.58991  |   20.58991  |    20.58991    | 
|           INSTR_RETIRED_ANY STAT          |  FIXC0  | 226158042308 | 14201949658 | 99177052283 |   56539510577  | 
|         CPU_CLK_UNHALTED_CORE STAT        |  FIXC1  | 123368278759 |  9075382636 | 52549591060 | 30842069689.75 | 
|         CPU_CLK_UNHALTED_REF STAT         |  FIXC2  | 108616628280 |  8250340590 | 45643583430 |   27154157070  | 
| FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE STAT |   PMC0  |  53174669103 |  3342307010 | 23240920556 | 13293667275.75 | 
| FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE STAT |   PMC1  |   40531639   |   9889323   |   10276947  |   10132909.75  | 
+-------------------------------------------+---------+--------------+-------------+-------------+----------------+
```
The custom event set is `FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE:PMC0,FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE:PMC1`. It defines two events programmed at the counters `PMC0` and `PMC1`. The automatically added events for the counters `FIXC0`, `FIXC0` abd `FIXC2` for Intel platforms. The event `Runtime (RDTSC) [s]` and its counter `TSC` is a virtual event. It is not possible to define this event or counter in a custom event set. Normally the runtime of an application is printed in the metrics tables defined by performance groups. Custom event sets have no derived metrics. To give a complete overview also for custom event sets, the runtime is printed as virtual event.

## Performance groups

For common tasks there exist pre-configured event sets. These groups provide useful event sets and compute common derived metrics. We try to provide a basic set of groups on all architectures. Due to the differing capabilities some groups may be processor specific. You can print available groups on an architecture with `likwid-perfctr -a`. For processor specific information about what events are chosen for the groups use the `-H -g group` switch. This gives you detailed documentation from which events the derived metrics are computed.

## Using multiple event sets or performance groups in a single run
Starting with LIKWID version 4.0.0 it is possible to measure multiple performance groups or custom event sets. Each event set can use all available performance counters. The event sets are switched periodically in a round-robin fashion. The default switch period is 2 seconds but you can alter this time on command line.
```
$ likwid-perfctr -C S0:0-3 -g L2 -g L3 -T 500ms ./a.out
```
This call measures the application pinned on the first 4 cores of socket 0. It starts with measuring the L2 performance group and after 500 milliseconds, it switches to the L3 group. Again, after 500ms, the L2 group is programmed and measured again. The output prints the results of both performance groups but only for the time that they were measured, hence `runtime_L2 + runtime_L3 = runtime_a.out`. The derived metrics use the group runtime, not the overall runtime. There is no extrapolation or anything similar done. If you want to know e.g. the L2 data volume for the whole run (under the assumption that it grows linear), you have to scale it yourself. Multiple groups are not supported by the stethoscope mode!

## Using the Marker API

The Marker API allows you to measure named regions of your code. Overlap or nesting of the regions is allowed. You can also enter a region multiple times, e.g. in a loop. The counters for each region are accumulated. In the threaded case, you can have serial and threaded regions.

The Marker API only reads out the counters. The configuration of the counters is still handled via the wrapper application `likwid-perfctr`. In order to use the LIKWID Marker API, you must include the file `likwid.h` and link your code against the LIKWID library.
Additionally you need Pthreads enabled during linking, commonly done by setting `-pthread` on the compilers command line. To allow you to quickly toggle the Marker API, the LIKWID header contains a set of macros which allow you to activate the Marker API by defining `LIKWID_PERFMON` during build of your software. You have to include the LIKWID header to your source code to ensure your code also compiles if LIKWID is not available.

For `gcc` or `icc` this look e.g. as:

```
$ gcc -O3 -fopenmp -pthread -o test dofp.c -DLIKWID_PERFMON -I<PATH_TO_LIKWID>/include -L<PATH_TO_LIKWID>/lib -llikwid -lm
```

Below is an example showing the usage of the Marker API for a serial code:

```
#include <likwid.h>

LIKWID_MARKER_INIT;
LIKWID_MARKER_THREADINIT;

LIKWID_MARKER_START("Compute");
// Your code to measure
LIKWID_MARKER_STOP("Compute");
LIKWID_MARKER_CLOSE;
```

For a threaded code it is important to call the following sequence of
function calls from the serial part of the program:

```
LIKWID_MARKER_INIT;
[...]
LIKWID_MARKER_CLOSE;
```

If you use the Marker API together with [[likwid-accessD|likwid-accessD]], it is necessary
to also call an initialization routine in a parallel region for each thread:

```
LIKWID_MARKER_THREADINIT;
```

For convenience there is also a simple API to pin your code or process or get
the processor id.

```
likwid_pinProcess(int processorId);
likwid_pinThread(int processorId);
likwid_getProcessorId();
```

LIKWID starting with release 4.0.0 introduces some more Marker API calls:
Switch between multiple event sets (causes much overhead compared to the other API functions):
```
LIKWID_MARKER_SWITCH;
```
Moreover, if you want to reduce the influences of `LIKWID_MARKER_START` you can register the region names in prior. This avoids creating the hash tables serially which can cause timing problems. It is optional!
```
LIKWID_MARKER_REGISTER("Compute")
```
If you want to process the current measurement values inside of your application:
```
LIKWID_MARKER_GET("Compute", nevents, events, time, count)
```
where `nevents` is `int*` defining the length of the given array `events` (type `double*`) and contains the number of filled entries at return. `time` has type `double*` and `count` has type `int*`.

**Note**: No whitespace characters are allowed in the region tag!

## Using the Marker API with Fortran 90

There is a native interface for using the LIKWID Marker API with Fortran 90 programs. You have to enable it in the `config.mk` file as it is not enabled by default. If you enable it, the Intel Fortran compiler flags are set. To change this to `gfortran` edit `./make/include_GCC.mk` to set `gfortran` with according flags.
You have to care that the fortran interface module `likwid.mod` is in your module include path and of course linked against the likwid library.

For the Intel fortran compiler this can look as follows:

```
$ ifort -I<PATH_TO_LIKWID>/include -O3 -o fortran chaos.F90 -L<PATH_TO_LIKWID>/lib -llikwid  -lpthread -lm -DLIKWID_PERFMON
```

There is a example how to use the Marker API in Fortran in the test directory (chaos.F90) and the examples directory (F-markerAPI.F90).
Code example:
```
call likwid_markerInit()
call likwid_markerThreadInit()

call likwid_markerStart("sub")
! Do stuff
call likwid_markerStop("sub")

call likwid_markerClose()
```

All functions that are available in the C Marker API are also available for Fortran 90, including switch and get.

## Marker API in other programming languages
The LIKWID team currently has no plans to provide the Marker API for other programming languages. But since LIKWID is open-source, everybody is welcome to create a module for his/her favorite programming language. Here is a list of projects offering the API in other languages:
- Java: https://github.com/jlewandowski/likwid-java-api
- Python: https://github.com/TomTheBear/likwid-python-api

## Defining custom performance groups

With recent versions of LIKWID it is easy to specify your own performance
groups or change existing ones. All groups are specified in terms of text files
in the directory $HOME/.likwid/groups/ARCH/, where ARCH is a short name for the processor microarchitecture. You can get the short name by running `likwid-perfctr -i` (since 5.11.2015). Adding a new group or changing an existing group is nothing more than editing a text file. The format is explained best on an example:

```
SHORT Double Precision MFlops/s

EVENTSET
FIXC0 INSTR_RETIRED_ANY
FIXC1 CPU_CLK_UNHALTED_CORE
PMC0  FP_COMP_OPS_EXE_SSE_FP_PACKED
PMC1  FP_COMP_OPS_EXE_SSE_FP_SCALAR
PMC2  FP_COMP_OPS_EXE_SSE_SINGLE_PRECISION
PMC3  FP_COMP_OPS_EXE_SSE_DOUBLE_PRECISION

METRICS
Runtime [s](s]) FIXC1*inverseClock
CPI  FIXC1/FIXC0
DP MFlops/s (DP assumed) 1.0E-06*(PMC0*2.0+PMC1)/time
Packed MUOPS/s   1.0E-06*PMC0/time
Scalar MUOPS/s 1.0E-06*PMC1/time
SP MUOPS/s 1.0E-06*PMC2/time
DP MUOPS/s 1.0E-06*PMC3/time

LONG
Double Precision MFlops/s
```

The order of the statements is important. The first tag marks a `SHORT` description of the group. Then follows a list of events which are measured. Of course only as many events as there are physical counters on an architecture can be measured but LIKWID will skip non-present counters at initialization. First comes the performance counter register and then separated by spaces the event. The supported events can be e.g. taken from the list printed with the `-e` flag. You can specify further options for the event by adding them to the register definition <COUNTER>:OPT1=VAL1:OPT2=VAL2 <EVENT>. After the `METRICS` tag, a list of derived metrics,
one metric per line, is specified. Every metric is made up of a formula (without spaces) and an short description (as it will appear in the table). The formula must follow C syntax. Preset variables that can be used in a metric are `time` for the runtime and `inverseClock` for the inverse clock of the current processor. Since the performance groups are interpreted by Lua, no rebuilding of LIKWID is needed anymore.

With the commit https://github.com/RRZE-HPC/likwid/commit/4849571d833315c96e2e14c8e16ea1a222587730 we added an additional folder that is checked for performance group files. Since every user should be able to create its own custom groups, LIKWID now checks also the folder $HOME/.likwid/groups/ARCH .

## The timeline mode

likwid-perfctr allows to measure a time resolved profile. With

```
$ likwid-perfctr -c N:0-7 -g CLOCK -t 2s > out.txt
```

you can measure the clock of the machines on CPU
cores 0-7 with a measurement every 2 seconds. This means the counters run will be read out every 2 seconds. This is implemented in a lightweight fashion. The output is to **stderr**. The syntax of the timeline mode output lines is:
```
<groupID> <numberOfEvents> <numberOfThreads> <Timestamp> <Event1_Thread1> <Event1_Thread2> ... <EventN_ThreadN>
```
The output of the timeline mode is different for custom event sets and performance groups. While for custom event sets the `EventX` refers to the raw count of event X, for performance groups the `EventX` means `MetricX`, thus lists the derived metrics for the different threads. In general, when using a performance group one is more interested in the derived metrics as in the raw counts, so I changed the behavior.

You can set multiple event sets on the commandline. After each measurement period, the event set is switched to the next one in a round-robin fashion. Please note, that when you want a read out every `2s` with multiple event sets, the read out is performed for each group every `2s*<numberOfEventSets>`.

**Notice**: Although LIKWID allows measurements in a microsecond granularity, there are some points to consider. Tests have shown that for measurements _below 100 milliseconds_, the periodically printed results are not valid results anymore (they are higher than expected) but the behavior of the results is still valid. E.g. if you try to resolve the burst memory transfers, you need results for small intervals. The memory bandwidth for each measurement may be higher than expected (could even be higher than the theoretical maximum of the machine) but the burst and non-burst traffic is clearly identifiable by highs and lows of the memory bandwidth results.


## The stethoscope mode

likwid-perfctr allows you to listen for a specific time what is happening on a node. This is useful if you want to look what a long running application currently makes in terms of performance. We use it to profile MPI codes, where we probably do not have access to the code. Stethoscope mode is also suited to be used for monitoring like it is used by [[likwid-agent|likwid-agent]]. Be careful not to rely too much on these measurements. Because you do not know what your code is actually doing it may happen that the result is volatile depending which time period you were measuring. Still it can give you a first idea what is going on with regard to basic performance properties.

Monitor double-precision FLOPs on the first eight processors for 10 seconds:
```
$ likwid-perfctr -c N:0-7 -g FLOPS_DP  -S 10s
```


## Output filters

You can use the option -o to specify output to a file. As described in the next section this file can also include placeholders for things as PID (process ID) or MPI rank. You must also give a file extension and here comes the output subsystem of LIKWID into play. LIKWID supports the common text output and the CSV format natively. If you specify `.txt` as suffix the raw text output is written to this file. If you specify another suffix likwid-perfctr will write the CSV output to a temporary file and call a script with the name of the suffix to convert the output to an arbitrary format or apply filtering of results. In the LIKWID
tree all filters are located in the filters directory. At the moment there is only
a filter for XML output. You can add further output filters by just adding new scripts to this directory. My scripts uses Perl but you can of course use any scripting language. If no filter script can be found,
the temporary file is renamed to the desired file name and consequently contains CSV output.

This allows you to tailor the output of likwid-perfctr, so that it fits well
into your tool chain. There is also a switch (`-O`) for directly generating CSV output
without calling a script. This is useful if likwid-perctr is used as
monitoring backend.

## Using likwid-perfctr for MPI programs

**Notice:** [[likwid-mpirun|likwid-mpirun]] offers an easier interface to measure hardware performance counters for MPI and hybrid applications.

To use likwid-perfctr for a MPI program, the most important issue is to care for the pinning of the processes to cores and to instruct likwid-perfctr which core belong to which process. The current solution to this problem is to pin the MPI process with a taskset and call likwid-perfctr with `-c N:0` notation to
enable logical pinning inside this cpuset. In order to distinguish the output for multiple processes the `-o` option allows to output all results to a file. 

The following placeholders can be used in the output file name:

  - `%j` - Environment variable `PBS_JOBID`
  - `%r` - MPI Rank for Intel MPI (env var `PMI_RANK`) and OpenMPI (env var `OMPI_COMM_WORLD_RANK`)
  - `%h` - Hostname
  - `%p` - Process ID (PID)

The output filename is specified as:

```
$ mpiexec -np <numberofProcesses> likwid-perfctr -c L:N:0 -g FLOPS_DP -o test_%h_%p.txt  ./a.out
```
A more detailed explanation of the combination LIKWID and MPI can be found at [[this page|TutorialMPI]].
