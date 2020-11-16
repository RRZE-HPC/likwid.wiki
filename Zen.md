# Architecture specific notes for AMD K17 (Zen)
## Performance groups

The following performance groups are partly based on the report by AMD fellow Paul J. Drongowski: Basic Performance Measurements for AMD Athlon™ 64, AMD Opteron™ and AMD Phenom™ Processors.
The groups are mainly copied from the AMD K16 (Kabini) architecture.

[AMD Zen Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/zen)

## Events
The input file for the events on AMD Zen can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_zen_events.txt). 

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#fixed-purpose-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#general-purpose-counters)
- [Cache-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#cache-wide-counters)
    - [L3 general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#l3-general-purpose-counters)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#energy-counters)

### Core-local counters
#### Fixed-purpose counters
The AMD&reg; Zen microarchitecture provides three fixed-purpose counters for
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
  <TD>INST_RETIRED_ANY</TD>
</TR>
<TR>
  <TD>FIXC1</TD>
  <TD>ACTUAL_CPU_CLOCK</TD>
</TR>
<TR>
  <TD>FIXC2</TD>
  <TD>MAX_CPU_CLOCK</TD>
</TR>
</TABLE>


#### General-purpose counters
The AMD&reg; Zen microarchitecture provides 4 general-purpose counters consisting of a config and a counter register.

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

### Cache-wide counters
#### L3 general-purpose counters
The AMD&reg; Zen microarchitecture provides 6 general-purpose counters for measuring L3 cache events. They consist of a config and a counter register. The counters are related to a
shared L3 cache (or Compute Complex), hence you get only one value per L3 cache (CCX).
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
  <TD>Set bits 56 to 63 in config register.</TD>
  <TD>Selects whether the accesses of an attached thread should be counted. Default all threads: 0xFF</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match&lt;0-3&gt;0xXXXX">match0</A></TD>
  <TD>4 bit hex value</TD>
  <TD>Set bits 48 to 51 in config register</TD>
  <TD>Selects whether accesses to a L3 cache slice should be counted. Default all slices: 0xF</TD>
</TR>
</TABLE>


### Socket-wide counters
#### Energy counters
The AMD&reg; Zen microarchitecture provides 2 energy counters (RAPL) for CPU core
and package energy. Keep in mind, that the CPU core counter returns one value
per CPU core, the package counter once per CPU socket.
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
  <TD>RAPL_PKG_ENERGY</TD>
</TR>
</TABLE>
