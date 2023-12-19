# Architecture specific notes for Intel&reg; SapphireRapids

Intel introduces with the IcelakeSP architecture a generic lookup and configuration mechanism for the Uncore units called "PMON Discovery mechanism" in the Uncore monitoring reference guide. The main idea is to provide the configuration of the performance monitoring units and their counters, called PMON blocks, at specific memory addresses to make it machine-readable. Although the Intel&reg; Icelake SP introduced it, almost all addresses/offsets/bits were documented. With Intel&reg; SapphireRapids, there are hardly any addresses/offsets/bits documented in the official documentation. Now, LIKWID has to perform the "PMON Discovery mechanism".

## Performance groups

[Intel&reg; SappireRapids Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/SPR)

## Events

The input file for the events on Intel&reg; SappireRapids can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_sapphirerapids_events.txt). The official event lists by Intel can be found [here](https://github.com/intel/perfmon/tree/main/SPR/events)

## Counters

- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#fixed-purpose-counters)
    - [Performance metric counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#performance-metric-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#general-purpose-counters)
    - [Thermal counter](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#thermal-counter)
    - [Core voltage counter](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#core-voltage-counter)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#energy-counters)
    - [Uncore management fixed-purpose counter](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#uncore-management-fixed-purpose-counter)
    - [Uncore management general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#uncore-management-general-purpose-counters)
    - [Last Level cache counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#last-level-cache-counters)
    - [Power control unit fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#power-control-unit-fixed-purpose-counters)
    - [Power control unit general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#power-control-unit-general-purpose-counters)
    - [Memory controller fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#memory-controller-fixed-purpose-counters)
    - [Memory controller general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#memory-controller-general-purpose-counters)
    - [Memory controller free-running counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#memory-controller-free-running-counters)
    - [UPI Link Layer counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#upi-link-layer-counters)
    - [M3UPI counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#m3upi-counters)
    - [IIO general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#iio-general-purpose-counters)
    - [IIO fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#iio-fixed-purpose-counters)
    - [IRP general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#irp-general-purpose-counters)
    - [Mesh-2-Memory general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#mesh-2-memory-general-purpose-counters)
    - [PCIe general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SapphireRapids#pcie-general-purpose-counters)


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

The Intel&reg; SapphireRapids microarchitecture provides 4 general-purpose counters consisting of a config and a counter register. If HyperThreading is disabled, each hardware thread provides 8 general-purpose counters.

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

The Intel&reg; SapphireRapids microarchitecture provides one register for the current core temperature.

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

The Intel&reg; SapphireRapids microarchitecture provides one register for the current core voltage.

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

The Intel&reg; SapphireRapids microarchitecture provides measurements of the current energy consumption through the RAPL interface.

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
  <TD>PWR_PP1_ENERGY (*)</TD>
</TR>
<TR>
  <TD>PWR3</TD>
  <TD>PWR_DRAM_ENERGY</TD>
</TR>
<TR>
  <TD>PWR4</TD>
  <TD>PWR_PLATFORM_ENERGY (+)</TD>
</TR>
</TABLE>

(*) Commonly not supported
(+) Often returns zeros 

