# Architecture specific notes for AMD K19 (Zen4)

[Official documentation](https://www.amd.com/en/support/tech-docs/processor-programming-reference-ppr-for-amd-family-19h-model-11h-revision-b1)

## Performance groups

[AMD Zen4 Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/zen4)

## Events
The input file for the events on AMD Zen4 can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_Zen4_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#fixed-purpose-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#general-purpose-counters)
- [Cache-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#cache-wide-counters)
    - [L3 general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#l3-general-purpose-counters)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#energy-counters)
    - [Data fabric counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#data-fabric-counters)
    - [UMC counters](https://github.com/RRZE-HPC/likwid/wiki/Zen4#umc-counters)

### Core-local counters

#### Fixed-purpose counters
The AMD&reg; Zen4 microarchitecture provides three fixed-purpose counters for
retired instructions, actual CPU core clock (MPerf: This register increments in 
proportion to the actual number of core clocks cycles while the core is in C0) and
maximum CPU core clock (APerf: Incremented by hardware at the
P0 frequency while the core is in C0).

##### Counters


<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>FIXC0</TD>
  <TD>INST_RETIRED_ANY (removed due to bad counts)</TD>
</TR>
<TR>
  <TD>FIXC1</TD>
  <TD>ACTUAL_CPU_CLOCK or APERF</TD>
</TR>
<TR>
  <TD>FIXC2</TD>
  <TD>MAX_CPU_CLOCK or MPERF</TD>
</TR>
</TABLE>


#### General-purpose counters
The AMD&reg; Zen4 microarchitecture provides 6 general-purpose counters consisting of a config and a counter register.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>PMC0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC5</TD>
  <TD>*</TD>
</TR>
</TABLE>

##### Available Options

<TABLE>
<TR>
  <TH>Option</TH>
  <TH>Argument</TH>
  <TH>Description</TH>
  <TH>Comment</TH>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#edgedetect">edgedetect</A></TD>
  <TD>N</TD>
  <TD>Set bit 18 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#kernel">kernel</A></TD>
  <TD>N</TD>
  <TD>Set bit 17 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD>The value for threshold can range between 0x0 and 0x7F</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
</TABLE>


##### Special handling for events
If you want to measure an event that can potentially increment more than 15 in one cycle, use the `MERGE` event in the next odd counter like `RETIRED_SSE_AVX_FLOPS_ALL:PMC0,MERGE:PMC1`.


### Cache-wide counters

#### L3 general-purpose counters

The AMD&reg; Zen4 microarchitecture provides 6 general-purpose counters for measuring L3 cache events. They consist of a config and a counter register. The counters are related to a shared L3 cache, hence you get only one value per L3 cache.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CPMC0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC5</TD>
  <TD>*</TD>
</TR>
</TABLE>

##### Available Options

Option | Argument | Operation | Comment
-------|----------|-----------|---------
[tid](https://github.com/RRZE-HPC/likwid/wiki/DescOptions#tid0xXXXX)|8 bit hex value|Set bits 56 to 63 in config register|Selects whether the accesses of an attached thread should be counted. Default all threads: 0x3
[cid](https://github.com/RRZE-HPC/likwid/wiki/DescOptions#cid0xXXXX)|3 bit hex value|Set bits 42 to 45 in config register|Selects which core should be counted. If not specified, the all-cores flag (bit 47) is set
[slice](https://github.com/RRZE-HPC/likwid/wiki/DescOptions#slice0xXXXX)|4 bit hex value|Set bits 48 to 51 in config register|Selects which L3 slice should be counted. If not specified, the all-slices flag (bit 46) is set

<TABLE>
<TR>
  <TH>Option</TH>
  <TH>Argument</TH>
  <TH>Description</TH>
  <TH>Comment</TH>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#tid0xXXXX">tid</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 56 to 63 in config register</TD>
  <TD>Selects whether the accesses of an attached thread should be counted. Default all threads: 0x3</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#cid0xXXXX">cid</A></TD>
  <TD>3 bit hex value</TD>
  <TD>Set bits 42 to 45 in config register</TD>
  <TD>Selects which core should be counted. If not specified, the special all-cores flag (bit 47) is set</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#slice0xXXXX">slice</A></TD>
  <TD>4 bit hex value</TD>
  <TD>Set bits 48 to 51 in config register</TD>
  <TD>Selects which L3 slice should be counted. If not specified, the special all-slices flag (bit 46) is set</TD>
</TR>
</TABLE>


### Socket-wide counters

#### Energy counters
The AMD&reg; Zen4 microarchitecture provides 2 energy counters (RAPL) for CPU core
and L3 slice energy. Keep in mind, that the CPU core counter returns one value
per CPU core, the L3 slice counter once per L3 slice (aka CCD or similar).

##### Counters


<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>PWR0</TD>
  <TD>RAPL_CORE_ENERGY</TD>
</TR>
<TR>
  <TD>PWR1</TD>
  <TD>RAPL_DRAM_ENERGY</TD>
</TR>
</TABLE>


#### Data fabric counters
The AMD&reg; Zen4 microarchitecture provides 4 data fabric counters (DF) once per socket. 

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>DFC0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>DFC1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>DFC2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>DFC3</TD>
  <TD>*</TD>
</TR>
</TABLE>

#### UMC counters

There are 64 config/counter pairs documented publically with the name `Core::X86::Msr::UMC_PerfMonCtl` and `Core::X86::Msr::UMC_PerfMonCntr` but there are not events documented, so the support is currently dropped. If you require it and have some publically documented events, open an issue.


