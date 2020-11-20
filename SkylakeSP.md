# Architecture specific notes for Intel&reg; Skylake X

## Performance groups


[Intel&reg; Skylake X Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/skylakeX)

## Events
The input file for the events on Intel&reg; Skylake X can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_skylakeX_events.txt). 

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#fixed-purpose-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#general-purpose-counters)
    - [Thermal counter](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#thermal-counter)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#energy-counters)
    - [Uncore management fixed-purpose counter](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#uncore-management-fixed-purpose-counter)
    - [Uncore management general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#uncore-management-general-purpose-counters)
    - [Last Level cache counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#last-level-cache-counters)
    - [Power control unit fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#power-control-unit-fixed-purpose-counters)
    - [Power control unit general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#power-control-unit-general-purpose-counters)
    - [Memory controller fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#memory-controller-fixed-purpose-counters)
    - [Memory controller general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#memory-controller-general-purpose-counters)
    - [UPI Link Layer counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#upi-link-layer-counters)
    - [M3UPI counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#m3upi-counters)
    - [IIO general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#iio-general-purpose-counters)
    - [IIO fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#iio-fixed-purpose-counters)
    - [IRP general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/SkylakeSP#irp-general-purpose-counters)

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

The Intel&reg; Skylake X microarchitecture provides 4-8 general-purpose counters consisting of a config and a counter register.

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

The Intel&reg; Skylake X microarchitecture provides measureing of offcore events in PMC counters. Therefore the stream of offcore events must be filtered using the OFFCORE_RESPONSE registers. The Intel&reg; Skylake microarchitecture has two of those registers. LIKWID defines some events that perform the filtering according to the event name. Although there are many bitmasks possible, LIKWID natively provides only the ones with response type ANY. Own filtering can be applied with the OFFCORE_RESPONSE_0_OPTIONS and OFFCORE_RESPONSE_1_OPTIONS events. Only for those events two more counter options are available:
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
  <TD>Check the <A HREF="http://www.Intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html">Intel&reg; Software Developer System Programming Manual, Vol. 3, Chapter Performance Monitoring</A> and <A HREF="https://download.01.org/perfmon/SKX">https://download.01.org/perfmon/SKL</A>.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match1</A></TD>
  <TD>22 bit hex value</TD>
  <TD>Input value is written to bits 16-37 in the OFFCORE_RESPONSE register</TD>
  <TD>Check the <A HREF="http://www.Intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html">Intel&reg; Software Developer System Programming Manual, Vol. 3, Chapter Performance Monitoring</A> and <A HREF="https://download.01.org/perfmon/SKX">https://download.01.org/perfmon/SKL</A>.</TD>
</TR>
</TABLE>


#### Thermal counter

The Intel&reg; Skylake X microarchitecture provides one register for the current core temperature.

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

The Intel&reg; Skylake X microarchitecture provides measurements of the current energy consumption through the RAPL interface.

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
</TABLE>

#### Last Level cache counters

The Intel&reg; Skylake X microarchitecture provides measurements of the LLC coherency engine in the uncore. The description from Intel&reg;:<BR>
<I>
The LLC coherence engine and Home agent (CHA) merges the caching agent and home
agent (HA) responsibilities of the chip into a single block. In its capacity as a caching
agent the CHA manages the interface between the core the IIO devices and the last
level cache (LLC). In its capacity as a home agent the CHA manages the interface
between the LLC and the rest of the UPI coherent fabric as well as the on die memory
controller.
</I><BR>
The LLC hardware performance counters are exposed to the operating system through the MSR interface. The maximal amount of supported coherency engines for the Intel&reg; Skylake X microarchitecture is 28. It may be possible that your systems does not have all CBOXes, LIKWID will skip the unavailable ones in the setup phase. The name CBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CBOX&lt;0-27&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-27&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-27&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-27&gt;C3</TD>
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
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#tid0xxxxx">tid</A></TD>
  <TD>9 bit hex value</TD>
  <TD>Set bits 0-8 in MSR_UNC_C&lt;0-27&gt;_PMON_BOX_FILTER register and bit 19 in the config register</TD>
  <TD>Bits 0-2 specify the thread, bits 3-8 the core. LIKWID 5.0 used wrongly an 8 bit hex value in bits 0-7.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#state0xxxxx">state</A></TD>
  <TD>10 bit hex value</TD>
  <TD>Set bits 17-26 in MSR_UNC_C&lt;0-27&gt;_PMON_BOX_FILTER register</TD>
  <TD>LLC F: 0x80,<BR>LLC M: 0x40,<BR>LLC E: 0x20,<BR>LLC S: 0x10,<BR>SF H: 0x08,<BR>SF E: 0x04,<BR>SF S: 0x02,<BR>LLC I: 0x01</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#opcode0xxxxx">opcode</A></TD>
  <TD>20 bit hex value</TD>
  <TD>Set bits 9-28 in MSR_UNC_C&lt;0-27&gt;_PMON_BOX_FILTER1 register</TD>
  <TD>A list of valid opcodes can be found in the <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon SP uncore Manual, section 3.1.1</A>. Bits 17,18 and 27,28 must be all 1. Is set by LIKWID.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match0</A></TD>
  <TD>2 bit hex address</TD>
  <TD>Set bits 30-31 in MSR_UNC_C&lt;0-27&gt;_PMON_BOX_FILTER1 register</TD>
  <TD>See the <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon SP uncore Manual</A> for more information.</TD>
  <TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match1-30xxxxx">match1</A></TD>
  <TD>6 bit hex value with filter mask 0x33</TD>
  <TD>Set bits 0-5 in MSR_UNC_C&lt;0-27&gt;_PMON_BOX_FILTER1 register</TD>
  <TD>See the <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon SP uncore Manual</A> for more information.</TD>
</TR>
</TABLE>

##### Special handling for events

The Intel&reg; Skylake X microarchitecture provides an event LLC_LOOKUP which can be filtered with the 'state' option. If no 'state' is set, LIKWID sets the state to 0x3FF, the default value to measure all lookups.

#### Uncore management fixed-purpose counter

The Intel&reg; Skylake X microarchitecture provides measurements of the management box in the uncore. The description from Intel&reg;:<BR>
<I>The UBox serves as the system configuration controller for Intel® Xeon® Processor
Scalable Memory Family<BR>
In this capacity, the UBox acts as the central unit for a variety of functions:</I>
- <I>The master for reading and writing physically distributed registers across using the
Message Channel.</I>
- <I>The UBox is the intermediary for interrupt traffic, receiving interrupts from the
system and dispatching interrupts to the appropriate core.</I>
- <I>The UBox serves as the system lock master used when quiescing the platform
(e.g., Intel® UPI bus lock).</I><BR>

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

The Intel&reg; Skylake X microarchitecture provides measurements of the management box in the uncore. The description from Intel&reg;:<BR>
<I>The UBox serves as the system configuration controller for Intel® Xeon® Processor
Scalable Memory Family<BR>
In this capacity, the UBox acts as the central unit for a variety of functions:</I>
- <I>The master for reading and writing physically distributed registers across using the
Message Channel.</I>
- <I>The UBox is the intermediary for interrupt traffic, receiving interrupts from the
system and dispatching interrupts to the appropriate core.</I>
- <I>The UBox serves as the system lock master used when quiescing the platform
(e.g., Intel® UPI bus lock).</I><BR>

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
</TABLE>


#### Power control unit fixed-purpose counters

The Intel&reg; Skylake X microarchitecture provides measurements of the power control unit (PCU) in the uncore. The description from Intel&reg;:<BR>
<I>
The PCU is the primary Power Controller for the Intel® Xeon® Processor Scalable
Memory Family die, responsible for distributing power to core/uncore components and
thermal management. It runs in firmware on an internal micro-controller and
coordinates the socket’s power states.<BR>
<B>Note</B>: Many power saving features are tracked as events in their respective units. For
     example, Intel&reg; QPI Link Power saving states and Memory CKE statistics are captured
     in the Intel&reg; QPI Perfmon and IMC Perfmon respectively.
</I>

The PCU offers four fixed-purpose counters to retrieve the cycles CPU cores stay in state C6, C3, P6 and P3.
The uncore management performance counters are exposed to the operating system through the MSR interface. The name WBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>WBOX0FIX</TD>
  <TD>CORES_IN_C3</TD>
</TR>
<TR>
  <TD>WBOX1FIX</TD>
  <TD>CORES_IN_C6</TD>
</TR>
<TR>
  <TD>WBOX2FIX</TD>
  <TD>CORES_IN_P3</TD>
</TR>
<TR>
  <TD>WBOX3FIX</TD>
  <TD>CORES_IN_P6</TD>
</TR>
</TABLE>


#### Power control unit general-purpose counters

The Intel&reg; Skylake X microarchitecture provides measurements of the power control unit (PCU) in the uncore. The description from Intel&reg;:<BR>
<I>
The PCU is the primary Power Controller for the Intel® Xeon® Processor Scalable
Memory Family die, responsible for distributing power to core/uncore components and
thermal management. It runs in firmware on an internal micro-controller and
coordinates the socket’s power states.<BR>
<B>Note</B>: Many power saving features are tracked as events in their respective units. For
     example, Intel&reg; QPI Link Power saving states and Memory CKE statistics are captured
     in the Intel&reg; QPI Perfmon and IMC Perfmon respectively.
</I>

The PCU performance counters are exposed to the operating system through the MSR interface. The name WBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>WBOX0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>WBOX1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>WBOX2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>WBOX3</TD>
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
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#occupancy_filter">occupancy_filter</A></TD>
  <TD>32 bit hex value</TD>
  <TD>Set bits 0-31 in<BR>MSR_UNC_PCU_PMON_BOX_FILTER register</TD>
  <TD>Band0: bits 0-7,<BR>Band1: bits 8-15,<BR>Band2: bits 16-23,<BR>Band3: bits 24-31</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#occupancy0xxxxx">occupancy</A></TD>
  <TD>2 bit hex value</TD>
  <TD>Set bit 14-15 in config register</TD>
  <TD>Cores<BR>in C0: 0x1,<BR>in C3: 0x2,<BR>in C6: 0x3</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#occ_edgedetect">occ_edgedetect</A></TD>
  <TD>N</TD>
  <TD>Set bit 31 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#occ_invert">occ_invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 30 in config register</TD>
  <TD></TD>
</TR>
</TABLE>


#### Memory controller fixed-purpose counters

The Intel&reg; Skylake X microarchitecture provides measurements of the integrated Memory Controllers (iMC) in the uncore. The description from Intel&reg;:<BR>
<I>The Intel® Xeon® Processor Scalable Memory Family integrated Memory Controller
provides the interface to DRAM and communicates to the rest of the Uncore through
the Mesh2Mem block.<BR>
The memory controller also provides a variety of RAS features, such as ECC, lockstep,
memory access retry, memory scrubbing, thermal throttling, mirroring, and rank
sparing.
</I>

The integrated Memory Controllers performance counters are exposed to the operating system through PCI interfaces. There may be two memory controllers in the system. There are four different PCI devices per memory controller, each covering one memory channel. Each channel has one fixed counter for the DRAM clock. The four channels of the first memory controller are MBOX0-3, the four channels of the second memory controller (if available) are named MBOX4-7. The name MBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;FIX</TD>
  <TD>DRAM_CLOCKTICKS</TD>
</TR>
</TABLE>

#### Memory controller general-purpose counters

The Intel&reg; Skylake X microarchitecture provides measurements of the integrated Memory Controllers (iMC) in the uncore. The description from Intel&reg;:<BR>
<I>The Intel® Xeon® Processor Scalable Memory Family integrated Memory Controller
provides the interface to DRAM and communicates to the rest of the Uncore through
the Mesh2Mem block.<BR>
The memory controller also provides a variety of RAS features, such as ECC, lockstep,
memory access retry, memory scrubbing, thermal throttling, mirroring, and rank
sparing.
</I>

The integrated Memory Controllers performance counters are exposed to the operating system through PCI interfaces. There may be two memory controllers in the system. There are four different PCI devices per memory controller, each covering one memory channel. Each channel has four different general-purpose counters. The four channels of the first memory controller are MBOX0-3, the four channels of the second memory controller (if available) are named MBOX4-7. The name MBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;C3</TD>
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
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
</TABLE>

#### UPI Link Layer counters

The Intel&reg; Skylake X microarchitecture uses a new intersocket communication
network. The name changed from QPI to UPI. The description from Intel&reg;:<BR>
<I>
Intel® Xeon® Processor Scalable Memory Family uses a new coherent interconnect
for scaling to multiple sockets known as Intel® Ultra Path Interconnect (Intel
UPI). Intel® UPI technology provides a cache coherent socket to socket
external communication interface between processors. The processor
implements 2 Intel® UPI links on -EP or 3 Intel® UPI links on -EX. Figures
below show a 2-socket or 4-socket server systems, as examples. Intel® UPI
is also used as a coherent communication interface between processors and
OEM 3rd party Node Controllers (XNC).
</I>
The SBOX hardware performance counters are exposed to the operating system
through PCI devices. There are 3 possible links, each providing three
general-purpose counters. The name SBOX was first used in Nehalem
architectures.<BR>
Description from Intel&reg;: <I>There are two Intel® UPI agents that share a
single mesh stop and a third agent in the EX part with its own mesh stop. These
links can be connected to a single destination (such as in DP), or can be
connected to two separate destinations (4s Ring or sDP). Therefore, it will be
necessary to count Intel® UPI statistics for each agent separately.</I>

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>SBOX&lt;0-2&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>SBOX&lt;0-2&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>SBOX&lt;0-2&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>SBOX&lt;0-2&gt;C3</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#nid0xxxxx">nid</A></TD>
  <TD>4 bit hex value</TD>
  <TD>Set bits 40-43 in config register and mandatory bit 45</TD>
  <TD>Note: Node 0 has value 0x1</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match0</A></TD>
  <TD>8 bit hex address</TD>
  <TD>Set bits 32-39 in config register</TD>
  <TD>See the <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon&reg; Processor Scalable Family Uncore Reference Manual</A> for more information.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match1</A></TD>
  <TD>10 bit hex address</TD>
  <TD>Set bits 46-55 in config register</TD>
  <TD>See the <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon&reg; Processor Scalable Family Uncore Reference Manual</A> for more information.</TD>
</TR>
</TABLE>

#### M3UPI counters

The Intel&reg; Skylake X microarchitecture uses a new intrasocket communication
network. Instead of a ring topology it uses now a mesh topology. The description from Intel&reg;:<BR>
<I>
M3UPI is the interface between the mesh and the Intel&reg; UPI Link Layer. It is
responsible for translating between mesh protocol packets and flits that are used for
transmitting data across the Intel&reg; UPI interface. It performs credit checking between
the local Intel&reg; UPI LL, the remote Intel&reg; UPI LL and other agents on the local mesh.
</I>
The RBOX hardware performance counters are exposed to the operating system
through PCI devices. There are up to 3 devices, each providing three
general-purpose counters. The name RBOX was first used in Nehalem
architectures.<BR>

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>RBOX&lt;0-2&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>RBOX&lt;0-2&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>RBOX&lt;0-2&gt;C2</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
</TABLE>

#### IIO general-purpose counters

<I>
IIO stacks are responsible for managing traffic between the PCIe domain and the Mesh
domain. The IIO PMON block is situated near the IIO stack’s traffic controller capturing
traffic controller as well as PCIe root port information. The traffic controller is
responsible for translating traffic coming in from the Mesh (through M2PCIe) and
processed by IRP into the PCIe domain to IO agents such as CBDMA, PCIe and MCP.
</I>
The IBOX hardware performance counters are exposed to the operating system
through MSR registers.<BR>
<ul>
<li>IBOX0*,IBAND0* and IUTIL0* is part of the CBDMA Stack</li>
<li>IBOX&lt;1-3&gt;*, IBAND&lt;1-3&gt;* and IUTIL&lt;1-3&gt;* is part of PCIe stack 0-2</li>
<li>IIO4 is part of the MCP stack 0</li>
</ul>

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>IBOX&lt;0-4&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>IBOX&lt;0-4&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>IBOX&lt;0-4&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>IBOX&lt;0-4&gt;C3</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>12 bit hex value</TD>
  <TD>Set bits 24-35 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#mask0-30xxxxx">mask0</A></TD>
  <TD>8 bit hex mask</TD>
  <TD>Channel mask filter, sets bits 36-43 in config register</TD>
  <TD>Check <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon&reg; Processor Scalable Family Uncore Reference Manual</A> for bit fields.</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#mask0-30xxxxx">mask1</A></TD>
  <TD>3 bit hex address</TD>
  <TD>FC mask, sets bits 44-46 in config register</TD>
  <TD>Check <A HREF="https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-uncore-performance-monitoring-manual.html">Intel&reg; Xeon&reg; Processor Scalable Family Uncore Reference Manual</A> for bit fields.</TD>
</TR>
</TABLE>

#### IIO fixed-purpose counters

<I>
IIO stacks are responsible for managing traffic between the PCIe domain and the Mesh
domain. The IIO PMON block is situated near the IIO stack’s traffic controller capturing
traffic controller as well as PCIe root port information. The traffic controller is
responsible for translating traffic coming in from the Mesh (through M2PCIe) and
processed by IRP into the PCIe domain to IO agents such as CBDMA, PCIe and MCP.
</I>
The IBOX hardware performance counters are exposed to the operating system
through MSR registers.<BR>
<ul>
<li>IBOX0*,IBAND0* and IUTIL0* is part of the CBDMA Stack</li>
<li>IBOX&lt;1-3&gt;*, IBAND&lt;1-3&gt;* and IUTIL&lt;1-3&gt;* is part of PCIe stack 0-2</li>
<li>IBOX4 is part of the MCP stack 0</li>
</ul>

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>IBOX&lt;0-4&gt;CLK</TD>
<TD>IUNIT_CLOCKTICKS</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PI0</TD>
<TD>BANDWIDTH_PORT0_IN</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PI1</TD>
<TD>BANDWIDTH_PORT1_IN</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PI2</TD>
<TD>BANDWIDTH_PORT2_IN</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PI3</TD>
<TD>BANDWIDTH_PORT3_IN</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PO0</TD>
<TD>BANDWIDTH_PORT0_OUT</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PO1</TD>
<TD>BANDWIDTH_PORT1_OUT</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PO2</TD>
<TD>BANDWIDTH_PORT2_OUT</TD>
</TR>
<TR>
<TD>IBAND&lt;0-4&gt;PO3</TD>
<TD>BANDWIDTH_PORT3_OUT</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;PI0</TD>
<TD>UTLILIZATION_PORT0_IN</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;PI1</TD>
<TD>UTLILIZATION_PORT1_IN</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;PI2</TD>
<TD>UTLILIZATION_PORT2_IN</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;PI3</TD>
<TD>UTLILIZATION_PORT3_IN</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;PO0</TD>
<TD>UTLILIZATION_PORT0_OUT</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;P1</TD>
<TD>UTLILIZATION_PORT1_OUT</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;P2</TD>
<TD>UTLILIZATION_PORT2_OUT</TD>
</TR>
<TR>
<TD>IUTIL&lt;0-4&gt;P3</TD>
<TD>UTLILIZATION_PORT3_OUT</TD>
</TR>
</TABLE>


#### IRP general-purpose counters

<I>
IRP is responsible for maintaining coherency for IIO traffic targeting coherent memory.
</I>
The IBOX hardware performance counters are exposed to the operating system
through MSR registers. Each device provides two counters<BR>
<ul>
<li>IRP0* is part of the CBDMA Stack</li>
<li>IRP&lt;1-3&gt;* is part of PCIe stack 0-2</li>
<li>IRP&lt;4-5&gt; is part of the MCP stack 0-1</li>
</ul>

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>IRP&lt;0-5&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>IRP&lt;0-5&gt;C1</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
</TABLE>
