# Using the perf_event backend with likwid-perfctr

Before building LIKWID set `USE_PERF_EVENT` in `config.mk` to `true`. This disables the native backend of LIKWID and integrates `perf_event`. While initializing the file `/proc/sys/kernel/perf_event_paranoid` is checked and some functions restricted to do only stuff allowed by the paranoid value:

  - `-1` - Allows measurements of the whole CPU, not only a specific PID. Allows reading of Uncore counters. The additional functionality of reading raw trancepoints is not supported by LIKWID, so no change to `0`.
  - `0` - Allows measurements of the whole CPU, not only a specific PID. Allows reading of Uncore counters.
  - `1` - Allows measurements of the PID identifying the started application (user- and kernel-space possible). No Uncore!
  - `2` - Allows measurements of the PID identifying the started application (only user-space possible). No Uncore!

For the paranoid levels `1` and `2` it is required to set the `--execpid` option on the command line to ensure only the started application is measured. For `0` and `-1` the `--execpid` option can be left out to measure anything that happens on the selected CPU (like the default backend of LIKWID does).

Specific flags for perf_event can be set with the `--perfflags` command line option.

Options are currently not supported because a translation table for LIKWID option names to perf_event option names is required.

If you want to measure some different application, you can use the command line option `--perfpid`.

For more information, see the ["LIKWID and perf_event"](https://github.com/RRZE-HPC/likwid/wiki/TutorialLikwidPerf) page. 

# Using the Nvidia GPU backend

With LIKWID 5.0 the Nvidia GPU backend is introduced. It allows measurements of single kernels using the Nvmon MarkerAPI (and later for all kernels in an application). In order to work, the library paths of CUDA and CUPTI must be in $LD_LIBRARY_PATH. In order to check whether it works, you can run [likwid-topology](https://github.com/RRZE-HPC/likwid/wiki/likwid-topology) whether it lists your GPU.

In the meantime, support for CUPTI as well as PerfWorks got implemented. You should be able to use LIKWID with any Nvidia GPU now.

For measurements, you have to specify which GPUs should be measured with `-G <gpulist>` like `-G 0,2` or `-G 0-1`. Moreover, you need to specify an event set with `-W <eventset>` where the events can be comma-separated. In order to see the available events, call `likwid-perfctr -e` and pipe the output to a pager like `less`. In contrast to CPUs, the number of available counters for a GPU and its subdomains is unclear. You still need to specify a counter for LIKWID like `GPU0`, `GPU1`, etc. as LIKWID used them in the metric formulas of the performance groups. So an example evenset could be `WRAPS_ACTIVE:GPU0,INST_ISSUED:GPU1`. For most handy use, the NVIDIA GPU backend also provides performance groups which are listed at `likwid-perfctr -a` below the ones for CPUs. They can be used as an event set and define a list of events and derived metrics.

As noted above, the NVIDIA GPU backend currently supports only measurements of kernels thus marked regions with the Nvmon MarkerAPI. The Nvmon MarkerAPI is very similar to the CPU instrumentation API MarkerAPI. Here are the calls for C:

- `NVMON_MARKER_INIT`: Initialize the library and set up event set for counting
- `NVMON_MARKER_REGISTER(str)`: Register a code region. Reduces the overhead but _optional_
- `NVMON_MARKER_START(str)`: Start a code region. The NvMarkerAPI measures only GPU activity, so CPU code in the region is not covered as long as no interaction with the GPU happens (data copy from memory to/from GPU, ...)
- `NVMON_MARKER_STOP(str)`: Stop a code region. Counter results are summed up for each traversal of the code region
- `NVMON_MARKER_CLOSE`: Close the library and write out results
- `NVMON_MARKER_SWITCH`: Switch to next event set in a round-robin fashion (experimental)
- `NVMON_MARKER_GET(regionTag, ngpus, nevents, events, time, count)`: Get the current results of a code region (not implemented yet)

Compile the code with `-DLIKWID_NVMON` and proper include `-I` and library path `-L` settings. LIKWID version < 5.4.0 uses `LIKWID_NVMARKER_` as prefix for the Nvidia GPU related MarkerAPI.

[Example code](https://github.com/RRZE-HPC/likwid/blob/master/examples/C-nvMarkerAPI.c)



## Nvidia GPU Permissions
The Nvidia libraries provide an option to allow profiling as a user. If you try out `likwid-perfctr` and it tells error 35 (`CUPTI_ERROR_INSUFFICIENT_PRIVILEGES`) in the output, see [this page](https://developer.nvidia.com/CUPTI_ERROR_INSUFFICIENT_PRIVILEGES) and follow the instructions [here](https://developer.nvidia.com/nvidia-development-tools-solutions-err_nvgpuctrperm-permission-issue-performance-counters#SolnAdminTag).

There is a temporary method using `sudo` but it has it's difficulties and therefore is **not** recommended. The LIKWID code loads the Nvidia libraries at runtime (`dlopen`) and thus requires common environment variables like `LD_LIBRARY_PATH` to be available. But some of these environment variables are rightfully deleted when using `sudo` for security reasons. In order to override this behavior, you have to forward all required variables into the `sudo` execution like this:
```
sudo PATH="$PATH" HOME="$HOME" LD_LIBRARY_PATH="$LD_LIBRARY_PATH" CUDA_HOME="$CUDA_HOME" likwid-perfctr ...
```
(This is not an exhausive list of environment variables required, just an example)


# Using the AMD GPU backend

With LIKWID 5.3 the AMD GPU backend is introduced. It allows measurements of single kernels using the Rocmon MarkerAPI (and later for all kernels in an application). In order to work, the library paths of ROCm must be in $LD_LIBRARY_PATH. In order to check whether it works, you can run [likwid-topology](https://github.com/RRZE-HPC/likwid/wiki/likwid-topology) whether it lists your AMD GPUs. It is also recommended to set the environment variable `ROCM_HOME=/path/to/rocm/installation`.

For measurements, you have to specify which GPUs should be measured with `-I <gpulist>` like `-I 0,2` or `-I 0-1`. Moreover, you need to specify an event set with `-R <eventset>` where the events can be comma-separated. In order to see the available events, call `likwid-perfctr -e` and pipe the output to a pager like `less`. In contrast to CPUs, the number of available counters for a GPU and its subdomains is unclear. You still need to specify a counter for LIKWID like `ROCM0`, `ROCM1`, etc. as LIKWID used them in the metric formulas of the performance groups. So an example evenset could be `ROCP_SQ_WAVES:ROCM0`. For most handy use, the AMD GPU backend also provides performance groups which are listed at `likwid-perfctr -a` below the ones for CPUs. They can be used as an event set and define a list of events and derived metrics.

As noted above, the AMD GPU backend currently supports only measurements of kernels thus marked regions with the Rocmon MarkerAPI. The Rocmon MarkerAPI is very similar to the CPU instrumentation API MarkerAPI. Here are the calls for C:

- `ROCMON_MARKER_INIT`: Initialize the library and set up event set for counting
- `ROCMON_MARKER_REGISTER(str)`: Register a code region. Reduces the overhead but _optional_
- `ROCMON_MARKER_START(str)`: Start a code region. The NvMarkerAPI measures only GPU activity, so CPU code in the region is not covered as long as no interaction with the GPU happens (data copy from memory to/from GPU, ...)
- `ROCMON_MARKER_STOP(str)`: Stop a code region. Counter results are summed up for each traversal of the code region
- `ROCMON_MARKER_CLOSE`: Close the library and write out results
- `ROCMON_MARKER_SWITCH`: Switch to next event set in a round-robin fashion (experimental)
- `ROCMON_MARKER_GET(regionTag, ngpus, nevents, events, time, count)`: Get the current results of a code region (not implemented yet)

Compile the code with `-DLIKWID_ROCMON` and proper include `-I` and library path `-L` settings.

[Example code](https://github.com/RRZE-HPC/likwid/blob/master/examples/C-rocmon-markerAPI.c)