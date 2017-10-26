# Architecture specific notes for Intel&reg; Skylake

## Performance groups


[Intel&reg; Skylake Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/skylake)

## Events
The input file for the events on Intel&reg; Skylake can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_skylake_events.txt). 

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#fixed-purpose-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#general-purpose-counters)
    - [Thermal counter](https://github.com/RRZE-HPC/likwid/wiki/Skylake#thermal-counter)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#energy-counters)
    - [Uncore management fixed-purpose counter](https://github.com/RRZE-HPC/likwid/wiki/Skylake#uncore-management-fixed-purpose-counter)
    - [Uncore management general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#uncore-management-general-purpose-counters)
    - [Last Level cache counters](https://github.com/RRZE-HPC/likwid/wiki/Skylake#last-level-cache-counters)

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

#### General-purpose counters
The Intel&reg; Skylake microarchitecture provides 4 general-purpose counters consisting of a config and a counter register.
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
  <TD></TD>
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

##### Special handling for events
The Intel&reg; Skylake microarchitecture provides measureing of offcore events in PMC counters. Therefore the stream of offcore events must be filtered using the OFFCORE_RESPONSE registers. The Intel&reg; Skylake microarchitecture has two of those registers. LIKWID defines some events that perform the filtering according to the event name. Although there are many bitmasks possible, LIKWID natively provides only the ones with response type ANY. Own filtering can be applied with the OFFCORE_RESPONSE_0_OPTIONS and OFFCORE_RESPONSE_1_OPTIONS events. Only for those events two more counter options are available:
<TABLE>
<TR>
  <TH>Option</TH>
  <TH>Argument</TH>
  <TH>Description</TH>
  <TH>Comment</TH>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match0</A></TD>
  <TD>16 bit hex value</TD>
  <TD>Input value masked with 0x8FFF and written to bits 0-15 in the OFFCORE_RESPONSE register</TD>
  <TD>Check the <A HREF="http://www.Intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html">Intel&reg; Software Developer System Programming Manual, Vol. 3, Chapter Performance Monitoring</A> and <A HREF="https://download.01.org/perfmon/BDW">https://download.01.org/perfmon/SKL</A>.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match1</A></TD>
  <TD>22 bit hex value</TD>
  <TD>Input value is written to bits 16-37 in the OFFCORE_RESPONSE register</TD>
  <TD>Check the <A HREF="http://www.Intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html">Intel&reg; Software Developer System Programming Manual, Vol. 3, Chapter Performance Monitoring</A> and <A HREF="https://download.01.org/perfmon/BDW">https://download.01.org/perfmon/SKL</A>.</TD>
</TR>
</TABLE>
The event MEM_TRANS_RETIRED_LOAD_LATENCY is not available because it needs programming of PEBS registers. PEBS is a kernel-level measurement facility for performance monitoring. Although we can program it from user-space, the results are always 0.


#### Thermal counter
The Intel&reg; Skylake microarchitecture provides one register for the current core temperature.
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

### Socket-wide counters
#### Energy counters
The Intel&reg; Skylake microarchitecture provides measurements of the current energy consumption through the RAPL interface.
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
The Intel&reg; Skylake microarchitecture provides measurements of the management box in the uncore.<BR>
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
The Intel&reg; Skylake microarchitecture provides measurements of the management box in the uncore.<BR>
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
The Intel&reg; Skylake microarchitecture provides measurements of the LLC coherency engine in the uncore.<BR>
The LLC hardware performance counters are exposed to the operating system through the MSR interface. The maximal amount of supported coherency engines for the Intel&reg; Skylake microarchitecture is 4. It may be possible that your systems does not have all CBOXes, LIKWID will skip the unavailable ones in the setup phase. The name CBOX originates from the Nehalem EX uncore monitoring.
##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CBOX&lt;0-3&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-3&gt;C1</TD>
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
