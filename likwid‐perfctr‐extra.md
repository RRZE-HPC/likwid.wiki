# Using custom event sets

`likwid-perfctr` allows you to specify custom event sets. You can measure as many events in one event set as there are physical counters on an architecture. You specify the event set as a comma separated list of event/counter pairs. **This is highly architecture dependent!** On Intel architectures, the fixed purpose events are added automatically to the event set if not already present. These fixed events are retired instructions (`INSTR_RETIRED_ANY:FIXC0`), clock cycles with the current frequency (`CPU_CLK_UNHALTED_CORE:FIXC1`) and clock cycles of the reference clock (`CPU_CLK_UNHALTED_REF:FIXC2`) while the CPU is running in unhalted state.

This could look like:
```
$ likwid-perfctr -C 0-3 -g FP_COMP_OPS_EXE_SSE_FP_PACKED_DOUBLE:PMC0,FP_COMP_OPS_EXE_SSE_FP_SCALAR_DOUBLE:PMC1 ./a.out

--------------------------------------------------------------------------------
CPU name:   Intel(R) Xeon(R) CPU E5-2690 v2 @ 3.00GHz
CPU type:   Intel Xeon IvyBridge EN/EP/EX processor
CPU clock:  3.00 GHz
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

# Using multiple event sets or performance groups in a single run
Starting with LIKWID version 4.0.0 it is possible to measure multiple performance groups or custom event sets. Each event set can use all available performance counters. The event sets are switched periodically in a round-robin fashion. The default switch period is 2 seconds but you can alter this time on command line using the `-T <time>` switch. Please be aware that not all architectures provide the `L2` and `L3` performance group, we can only provide performance groups, if the architecture offers the required events.
```
$ likwid-perfctr -C S0:0-3 -g L2 -g L3 -T 500ms ./a.out
```
This call measures the application pinned on the first 4 cores of socket 0. It starts with measuring the L2 performance group and after 500 milliseconds, it switches to the L3 group. Again, after 500ms, the L2 group is programmed and measured again. The output prints the results of both performance groups but only for the time that they were measured, hence `runtime_L2 + runtime_L3 = runtime_a.out`. The derived metrics use the group runtime, not the overall runtime. There is no extrapolation or anything similar done. If you want to know e.g. the L2 data volume for the whole run (under the assumption that it grows linear), you have to scale it yourself. Multiple groups are not supported by the stethoscope mode!

# Defining custom performance groups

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

With the commits https://github.com/RRZE-HPC/likwid/commit/75bb5737f039c0bf739ebfe728f78768d5748eeb and https://github.com/RRZE-HPC/likwid/commit/88dedc39e02d3b7e171503807836a1d70f1b13ec we changed the internal calculator to a Lua-based version. Starting with these commits, you don't need to specify event options anymore in the metric formulas. All performance groups were changed to reflect this.

# Output filters

You can use the option -o to specify output to a file. As described in the next section this file can also include placeholders for things as PID (process ID) or MPI rank. You must also give a file extension and here comes the output subsystem of LIKWID into play. LIKWID supports the common text output and the CSV format natively. If you specify `.txt` as suffix the raw text output is written to this file. If you specify another suffix likwid-perfctr will write the CSV output to a temporary file and call a script with the name of the suffix to convert the output to an arbitrary format or apply filtering of results. In the LIKWID
tree all filters are located in the `filters` directory. At the moment there are filters for XML and JSON output. You can add further output filters by just adding new scripts to this directory. My scripts uses Perl but you can of course use any scripting language. If no filter script can be found,
the temporary file is renamed to the desired file name and consequently contains CSV output.

This allows you to tailor the output of likwid-perfctr, so that it fits well
into your tool chain. There is also a switch (`-O`) for directly generating CSV output
without calling a script. This is useful if likwid-perctr is used as
monitoring backend.

# Using likwid-perfctr for MPI programs

**Notice:** [likwid-mpirun](https://github.com/RRZE-HPC/likwid/wiki/Likwid-Mpirun) offers an easier interface to measure hardware performance counters for MPI and hybrid applications.

To use likwid-perfctr for a MPI program, the most important issue is to care for the pinning of the processes to cores and to instruct likwid-perfctr which core belong to which process. The current solution to this problem is to pin the MPI process with a taskset and call likwid-perfctr with `-c N:0` notation to
enable logical pinning inside this cpuset. In order to distinguish the output for multiple processes the `-o` option allows to output all results to a file.

The following placeholders can be used in the output file name:

  - `%j` - Environment variable `PBS_JOBID`
  - `%r` - MPI Rank for Intel MPI (env var `PMI_RANK`) and OpenMPI (env var `OMPI_COMM_WORLD_RANK`)
  - `%h` - Hostname
  - `%p` - Process ID (PID)

The output filename is specified as:

```
$ mpiexec -np <numberofProcesses> likwid-perfctr -c L:N:0 -g BRANCH -o test_%h_%p.txt  ./a.out
```
A more detailed explanation of the combination LIKWID and MPI can be found at [this page](https://github.com/RRZE-HPC/likwid/wiki/TutorialMPI).

# Using the GENERIC_EVENT

With LIKWID 5.0, there exists a new event called `GENERIC_EVENT` which exists for **all** supported counter types.

Sometimes, an event definition is not an event name but the setting for the configuration registers in hexadecimal format:
- all fields are mentioned separately like `config=0x05,umask=0x78`. An example for this are the perf_event event files `/sys/devices/<unit>/events/*`
- one value for the whole register like `0x437805`. The important part for x86 systems is `0x7805` which can be translated to `config=0x05,umask=0x78`. The `0x430000` refers to the enable bit (`0x400000`), the "count in user-space bit" (`0x10000`) and "count in kernel-space bit" (`0x200000`). These bits are managed by the LIKWID library and are not required when using the GENERIC_EVENT. Be aware that LIKWID by default activates only the "count in user-space bit". If you want to count kernel-space events as well, use the `KERNEL` option. In order to decode which parts of these whole register specifications are required, refer to the vendor documentation or (partly) see `/sys/devices/<unit>/format/*`.

If you know the settings, the `GENERIC_EVENT` can be used:

```
GENERIC_EVENT:<COUNTER>:CONFIG=0x05:UMASK=0x78
```

The `<COUNTER>` tells LIKWID which unit and counter to use and how to write the settings to the configuration register. If the `<COUNTER>` provides additional options like `THRESHOLD` or `EDGEDETECT`, you can use them as well.


# Using custom event or counter-related options
Some events or counters provide additional [configuration options](https://github.com/RRZE-HPC/likwid/wiki/DescOptions) which can be used to filter or extend the measurement. Some events require specific options to be set by default which is handled by LIKWID. The options are listed in the event and counter list `likwid-perfctr -e` and if you search for a substring in an event `likwid-perfctr -E <str>`:

The options for the counters. Those can be used with every event that is programmable on the counter but setting an option might not make sense for the event. The following counters and events are for [Intel Skylake Desktop](https://github.com/RRZE-HPC/likwid/wiki/Skylake)
```
FIXC0, Fixed counters, KERNEL|ANYTHREAD
FIXC1, Fixed counters, KERNEL|ANYTHREAD
FIXC2, Fixed counters, KERNEL|ANYTHREAD
PMC0, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|ANYTHREAD|IN_TRANSACTION
PMC1, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|ANYTHREAD|IN_TRANSACTION
PMC2, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|ANYTHREAD|IN_TRANSACTION|IN_TRANSACTION_ABORTED
PMC3, Core-local general purpose counters, EDGEDETECT|THRESHOLD|INVERT|KERNEL|ANYTHREAD|IN_TRANSACTION
```

Some events require a default configuration for a set of the options. This is shown here by the set of `UOPS_EXECUTED` events:
```
UOPS_EXECUTED_THREAD, 0xB1, 0x1, PMC
UOPS_EXECUTED_USED_CYCLES, 0xB1, 0x1, PMC, THRESHOLD=0x1
UOPS_EXECUTED_STALL_CYCLES, 0xB1, 0x1, PMC, THRESHOLD=0x1|INVERT=0x1
UOPS_EXECUTED_TOTAL_CYCLES, 0xB1, 0x1, PMC, THRESHOLD=0xA|INVERT=0x1
UOPS_EXECUTED_CYCLES_GE_1_UOPS_EXEC, 0xB1, 0x1, PMC, THRESHOLD=0x1
UOPS_EXECUTED_CYCLES_GE_2_UOPS_EXEC, 0xB1, 0x1, PMC, THRESHOLD=0x2
UOPS_EXECUTED_CYCLES_GE_3_UOPS_EXEC, 0xB1, 0x1, PMC, THRESHOLD=0x3
UOPS_EXECUTED_CYCLES_GE_4_UOPS_EXEC, 0xB1, 0x1, PMC, THRESHOLD=0x4
```

The event `UOPS_EXECUTED_THREAD` "Counts the number of uops to be executed per-thread each cycle" (Intel documentation). In this case the `THRESHOLD` (Intel calls it "cmask") defines a `>=` condition and `INVERT` changes it to `<`. There are other events with default options which use the `THRESHOLD` with a different outcome. The `USED_CYCLES` event increments only if there is at least `0x1` uop to be executed. The `USED_CYCLES` event is consequently equal to the `UOPS_EXECUTED_CYCLES_GE_1_UOPS_EXEC` event (`GE` for Greater-or-Equal). So, the `UOPS_EXECUTED_CYCLES_GE_*_UOPS_EXEC` events count only cycles where are more or equal uops dispatched as specified in `THRESHOLD`. The `STALL_CYCLES` event "Counts cycles during which no uops were dispatched from the Reservation Station (RS) per thread" (Intel documentation), so the it increments in cycles if `uops < 0x1`, so only at cycles with `0` dispatched uop. The `TOTAL_CYCLES` event uses the same method but increments if `uops < 10`, which is all cycles because the hardware cannot dispatch more then "10" uops per cycle (it's less than 10).

You can define own counter options by adding them to the event on the command line:
```
likwid-perfctr -C 0 -g ARITH_DIVIDER_ACTIVE:PMC0:EDGEDETECT=0x1:THRESHOLD=0x1 ./app
```

The event `ARITH_DIVIDER_ACTIVE:PMC0:EDGEDETECT=0x1:THRESHOLD=0x1` count at each activation of the divide unit, it "detects the edges" but only the "start edge" (`THRESHOLD=0x1`) since after the "end edge" the increment would be zero. If this event is not documented by Intel, I add the event+option combination often as `ARITH_DIVIDER_COUNT` for convinience.

In performance groups, you can add options like this:
```
[...]
PMC0:EDGEDETECT=0x1:THRESHOLD=0x1 ARITH_DIVIDER_ACTIVE
[...]
Divide unit activations per second PMC0:EDGEDETECT=0x1:THRESHOLD=0x1/time
```

In order to check what the options mean for a specific architecture and what is happened if you use them, check the "Architectures" section in the Wiki.