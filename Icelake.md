# Architecture specific notes for Intel&reg; Icelake

## Performance groups

[Intel&reg; Icelake Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/ICL)

## Events

The input file for the events on Intel&reg; Icelake can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_icelake_events.txt). 

## Counters

- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#fixed-purpose-counters)
    - [Performance metric counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#performance-metric-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#general-purpose-counters)
    - [Thermal counter](https://github.com/RRZE-HPC/likwid/wiki/Icelake#thermal-counter)
    - [Core voltage counter](https://github.com/RRZE-HPC/likwid/wiki/Icelake#core-voltage-counter)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#energy-counters)
    - [Uncore management fixed-purpose counter](https://github.com/RRZE-HPC/likwid/wiki/Icelake#uncore-management-fixed-purpose-counter)
    - [Uncore management general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#uncore-management-general-purpose-counters)
    - [Last Level cache counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#last-level-cache-counters)
    - [Memory controller counters](https://github.com/RRZE-HPC/likwid/wiki/Icelake#memory-controller-counters)

### Core-local counters

#### Fixed-purpose counters

Since the Core2 microarchitecture, Intel&reg; provides a set of fixed-purpose counters. Each can measure only one specific event.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>FIXC0</TD>
  <TD>INSTR_RETIRED_ANY</TD>
</TR>
<TR>
  <TD>FIXC1</TD>
  <TD>CPU_CLK_UNHALTED_CORE</TD>
</TR>
<TR>
  <TD>FIXC2</TD>
  <TD>CPU_CLK_UNHALTED_REF</TD>
</TR>
<TR>
  <TD>FIXC3</TD>
  <TD>TOPDOWN_SLOTS</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#anythread">anythread</A></TD>
  <TD>N</TD>
  <TD>Set bit 2+(index*4) in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#kernel">kernel</A></TD>
  <TD>N</TD>
  <TD>Set bit (index*4) in config register</TD>
  <TD></TD>
</TR>
</TABLE>

#### Performance metric counters

With the Intel&reg; Icelake microarchitecture a new class of core-local counters was introduced, the so-called perf-metrics. The reflect the first level of the <A HREF="https://software.intel.com/content/www/us/en/develop/documentation/vtune-cookbook/top/methodologies/top-down-microarchitecture-analysis-method.html">Top-down Microarchitecture Analysis</A> tree.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>TMA0</TD>
  <TD>RETIRING</TD>
</TR>
<TR>
  <TD>TMA1</TD>
  <TD>BAD_SPECULATION</TD>
</TR>
<TR>
  <TD>TMA2</TD>
  <TD>FRONTEND_BOUND</TD>
</TR>
<TR>
  <TD>TMA3</TD>
  <TD>BACKEND_BOUND</TD>
</TR>
</TABLE>

The events return the fraction of slots used by the event. 


#### General-purpose counters

The Intel&reg; Icelake microarchitecture provides 4 general-purpose counters consisting of a config and a counter register.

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
  <TD>* (only available without HyperThreading)</TD>
</TR>
<TR>
  <TD>PMC5</TD>
  <TD>* (only available without HyperThreading)</TD>
</TR>
<TR>
  <TD>PMC6</TD>
  <TD>* (only available without HyperThreading)</TD>
</TR>
<TR>
  <TD>PMC7</TD>
  <TD>* (only available without HyperThreading)</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#anythread">anythread</A></TD>
  <TD>N</TD>
  <TD>Set bit 21 in config register</TD>
  <TD>The anythread option is deprecated! Please check the documentation how to use it on Icelake</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#in_transaction">in_transaction</A></TD>
  <TD>N</TD>
  <TD>Set bit 32 in config register</TD>
  <TD>Only available if Intel&reg; Transactional Synchronization Extensions are available</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#in_transaction_aborted">in_transaction_aborted</A></TD>
  <TD>N</TD>
  <TD>Set bit 33 in config register</TD>
  <TD>Only counter PMC2 and only if Intel&reg; Transactional Synchronization Extensions are available</TD>
</TR>
</TABLE>

#### Thermal counter

The Intel&reg; Icelake microarchitecture provides one register for the current core temperature.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>TMP0</TD>
  <TD>TEMP_CORE</TD>
</TR>
</TABLE>


#### Core voltage counter

The Intel&reg; Icelake microarchitecture provides one register for the current core voltage.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>VTG0</TD>
  <TD>VOLTAGE_CORE</TD>
</TR>
</TABLE>


### Socket-wide counters

#### Energy counters

The Intel&reg; Icelake microarchitecture provides measurements of the current energy consumption through the RAPL interface.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>PWR0</TD>
  <TD>PWR_PKG_ENERGY</TD>
</TR>
<TR>
  <TD>PWR1</TD>
  <TD>PWR_PP0_ENERGY</TD>
</TR>
<TR>
  <TD>PWR2</TD>
  <TD>PWR_PP1_ENERGY</TD>
</TR>
<TR>
  <TD>PWR3</TD>
  <TD>PWR_DRAM_ENERGY</TD>
</TR>
<TR>
  <TD>PWR4</TD>
  <TD>PWR_PLATFORM_ENERGY</TD>
</TR>
</TABLE>

#### Uncore management fixed-purpose counter

The Intel&reg; Icelake microarchitecture provides measurements of the management box in the uncore.<BR>
The single fixed-purpose counter counts the clock frequency of the clock source of the uncore.
The uncore management performance counters are exposed to the operating system through the MSR interface. The name UBOX originates from the Nehalem EX uncore monitoring.

##### Counter

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>UBOXFIX</TD>
  <TD>UNCORE_CLOCK</TD>
</TR>
</TABLE>

### Uncore management general-purpose counters

The Intel&reg; Icelake microarchitecture provides measurements of the management box in the uncore.<BR>
The uncore management performance counters are exposed to the operating system through the MSR interface. The name UBOX originates from the Nehalem EX uncore monitoring.

##### Counter

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>UBOX0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>UBOX1</TD>
  <TD>*</TD>
</TR>
</TABLE>


#### Last Level cache counters

The Intel&reg; Icelake microarchitecture provides measurements of the LLC coherency engine in the uncore.<BR>
The LLC hardware performance counters are exposed to the operating system through the MSR interface. The maximal amount of supported coherency engines for the Intel&reg; Icelake microarchitecture is 8. It may be possible that your systems does not have all CBOXes, LIKWID will skip the unavailable ones in the setup phase. The name CBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CBOX&lt;0-7&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-7&gt;C1</TD>
  <TD>*</TD>
</TR>
</TABLE>

##### Available Options

<TABLE>
<TR>
  <TH>Option</TH>
  <TH>Argument</TH>
  <TH>Operation</TH>
  <TH>Comment</TH>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#edgedetect">edgedetect</A></TD>
  <TD>N</TD>
  <TD>Set bit 18 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>5 bit hex value</TD>
  <TD>Set bits 24-28 in config register</TD>
  <TD></TD>
</TR>


#### Memory controller counters

The Intel&reg; Icelake microarchitecture provides measurements of the memory controllers in the uncore<BR>
The memory controller is exposed through MMIO and provides three free-running counters.

##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MBOX0C0</TD>
  <TD>IO_REQUESTS</TD>
</TR>
<TR>
  <TD>MBOX0C1</TD>
  <TD>DRAM_READS</TD>
</TR>
<TR>
  <TD>MBOX0C2</TD>
  <TD>DRAM_WRITES</TD>
</TR>
</TABLE>
