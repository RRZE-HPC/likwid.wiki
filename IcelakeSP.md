# Architecture specific notes for Intel&reg; Icelake SP

Intel introduces with the IcelakeSP architecture a generic lookup and configuration mechanism for the Uncore units called "PMON Discovery mechanism" in the Uncore monitoring reference guide. It is mentioned a few times in the document but not described in detail. The main idea seems to be to provide the configuration of the performance monitoring units and their counters, called PMON blocks, at specific memory addresses to make it machine-readable. Part of the unit-specific configurations is the "Global Status bit". It is required to establish the mapping between units and bit offsets in the global overflow status register. Since the mechanism is not documented and the bit offsets are unknown, LIKWID does not use this global overflow status register but only the unit-local overflow registers. So in order to detect overflows, LIKWID reads each unit-local overflow register for all units that are part of the event set. 

The unit to bit offset mapping is fixed for architecture before IcelakeSP and therefore documented in the appropriate Uncore monitoring reference guides.
LIKWID uses a single read of the global status register to know which unit overflowed to further read the unit-local overflow status register to identify the overflowed counter.
This requires commonly less read operations.

## Performance groups

[Intel&reg; Icelake SP Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/ICX)

## Events

The input file for the events on Intel&reg; Icelake SP can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_icelakeX_events.txt). 

## Counters

- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#core-local-counters)
    - [Fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#fixed-purpose-counters)
    - [Performance metric counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#performance-metric-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#general-purpose-counters)
    - [Thermal counter](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#thermal-counter)
    - [Core voltage counter](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#core-voltage-counter)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#socket-wide-counters)
    - [Energy counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#energy-counters)
    - [Uncore management fixed-purpose counter](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#uncore-management-fixed-purpose-counter)
    - [Uncore management general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#uncore-management-general-purpose-counters)
    - [Last Level cache counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#last-level-cache-counters)
    - [Power control unit fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#power-control-unit-fixed-purpose-counters)
    - [Power control unit general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#power-control-unit-general-purpose-counters)
    - [Memory controller fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#memory-controller-fixed-purpose-counters)
    - [Memory controller general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#memory-controller-general-purpose-counters)
    - [Memory controller free-running counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#memory-controller-free-running-counters)
    - [UPI Link Layer counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#upi-link-layer-counters)
    - [M3UPI counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#m3upi-counters)
    - [IIO general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#iio-general-purpose-counters)
    - [IIO fixed-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#iio-fixed-purpose-counters)
    - [IRP general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#irp-general-purpose-counters)
    - [Mesh-2-Memory general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#mesh-2-memory-general-purpose-counters)
    - [PCIe general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/IcelakeSP#pcie-general-purpose-counters)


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

The Intel&reg; IcelakeSP microarchitecture provides 4 general-purpose counters consisting of a config and a counter register.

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

The Intel&reg; IcelakeSP microarchitecture provides one register for the current core temperature.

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

The Intel&reg; IcelakeSP microarchitecture provides one register for the current core voltage.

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

The Intel&reg; IcelakeSP microarchitecture provides measurements of the current energy consumption through the RAPL interface.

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

#### Uncore management fixed-purpose counter

The Intel&reg; Icelake X microarchitecture provides measurements of the management box in the uncore. The description from Intel&reg;:<BR>
<I>The UBox serves as the system configuration controller for Intel® Xeon® Processor
Scalable Memory Family<BR>
In this capacity, the UBox acts as the central unit for a variety of functions:</I>
- <I>The master for reading and writing physically distributed registers across using the
Message Channel.</I>
- <I>The UBox is the intermediary for interrupt traffic, receiving interrupts from the
system and dispatching interrupts to the appropriate core.</I>
- <I>The UBox serves as the system lock master used when quiescing the platform
(e.g., Intel&reg; UPI bus lock).</I><BR>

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

#### Last Level cache counters

The Intel&reg; Icelake X microarchitecture provides measurements of the LLC coherency engine in the uncore. The description from Intel&reg;:<BR>
<I>
The LLC coherence engine and Home agent (CHA) merges the caching agent and home
agent (HA) responsibilities of the chip into a single block. In its capacity as a caching
agent the CHA manages the interface between the core the IIO devices and the last
level cache (LLC). In its capacity as a home agent the CHA manages the interface
between the LLC and the rest of the UPI coherent fabric as well as the on die memory
controller.
</I><BR>
The LLC hardware performance counters are exposed to the operating system through the MSR interface. The maximal amount of supported coherency engines for the Intel&reg; Icelake X microarchitecture is 40. It may be possible that your systems does not have all CBOXes, LIKWID will skip the unavailable ones in the setup phase. The name CBOX originates from the Nehalem EX uncore monitoring.

##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CBOX&lt;0-39&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-39&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-39&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0-39&gt;C3</TD>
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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#match0-30xxxxx">match0</A></TD>
  <TD>28 bit hex value</TD>
  <TD>Set bits 32-57 in config register named UmaskExt</TD>
  <TD>Only for events LLC_LOOKUP, TOR_INSERTS and TOR_OCCUPANCY events. Check uncore documentation for explanations</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#state0xxxxx">state</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 8-15 in config register, similar to umask</TD>
  <TD>Only for event LLC_LOOKUP<BR>LLC F: 0x80,<BR>LLC M: 0x40,<BR>LLC E: 0x20,<BR>LLC S: 0x10,<BR>SF H: 0x08,<BR>SF E: 0x04,<BR>SF S: 0x02,<BR>LLC I: 0x01</TD>
</TR>
</TABLE>

##### Special handling for events

Event LLC_LOOKUP uses the umask field for the state specification. Further filters are in a field called UmaskExt. These filters can be addressed with the MASK0 option, thus LLC_LOOKUP_I:CBOX0C0:MATCH0=0x8 would count cache lines in I (=invalid) state filtered by RFOs (MATCH0=0x8). Most LLC_LOOKUP events use umask/state 0xFF for all states. If you want to use multiple states, use the STATE option like STATE=0xE for all SF states.

Bit for the MATCH0 option for LLC_LOOKUP event:
<TABLE>
<TR>
<TH>Bit offset</TH>
<TH>Description</TH>
</TR>
<TR>
  <TD>0</TD>
  <TD>Data Reads- local or remote. includes prefetches</TD>
</TR>
<TR>
  <TD>1</TD>
  <TD>All write transactions to the LLC - including writebacks to LLC and uncacheable write transactions<BR>Does not include evict cleans or invalidates</TD>
</TR>
<TR>
  <TD>2</TD>
  <TD>Flush or Invalidates</TD>
</TR>
<TR>
  <TD>3</TD>
  <TD>RFOs - local or remote. includes prefetches</TD>
</TR>
<TR>
  <TD>4</TD>
  <TD>Code Reads- local or remote. includes prefetches</TD>
</TR>
<TR>
  <TD>5</TD>
  <TD>Any local or remote transaction to the LLC. Includes prefetches</TD>
</TR>
<TR>
  <TD>6</TD>
  <TD>Any local transaction to LLC, including prefetches from Core</TD>
</TR>
<TR>
  <TD>7</TD>
  <TD>Any local prefetch to LLC from an LLC</TD>
</TR>
<TR>
  <TD>8</TD>
  <TD>Any local prefetch to LLC from Core</TD>
</TR>
<TR>
  <TD>9</TD>
  <TD>Snoop transactions to the LLC from a remote agent</TD>
</TR>
<TR>
  <TD>10</TD>
  <TD>Non-snoop transactions to the LLC from a remote agent</TD>
</TR>
<TR>
  <TD>11</TD>
  <TD>Transactions to locally homed addresses</TD>
</TR>
<TR>
  <TD>12</TD>
  <TD>Transactions to remotely homed addresses</TD>
</TR>

The events TOR_INSERTS and TOR_OCCUPANCY also use the UmaskExt field but with different width and meaning:
<TABLE>
<TR>
<TH>Bit offset</TH>
<TH>Description</TH>
</TR>
<TR>
  <TD>0</TD>
  <TD>Just entries that Hit the LLC - Bit offsets 0 is XORed with bit offset 1. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>1</TD>
  <TD>Just entries that Missed the LLC - Bit offsets 1 is XORed with bit offset 0. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>2</TD>
  <TD>Filter on requests to memory mapped to DDR</TD>
</TR>
<TR>
  <TD>3</TD>
  <TD>Filter on requests to memory mapped to PMM</TD>
</TR>
<TR>
  <TD>4</TD>
  <TD>Filter on requests to memory mapped to HBM</TD>
</TR>
<TR>
  <TD>5</TD>
  <TD>Filter on requests to memory mapped to MMCFG space</TD>
</TR>
<TR>
  <TD>6</TD>
  <TD>Filter on requests to memory mapped to MMIO space</TD>
</TR>
<TR>
  <TD>7</TD>
  <TD>Match on Remote Node Target - Bit offsets 7 is XORed with bit offset 8. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>8</TD>
  <TD>Match on Local Node Target - Bit offsets 8 is XORed with bit offset 7. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>9</TD>
  <TD>Filter by Opcodes</TD>
</TR>
<TR>
  <TD>10</TD>
  <TD>Filter by PreMorphed Opcodes</TD>
</TR>
<TR>
  <TD>11-21</TD>
  <TD>Match on Opcode - 11b IDI Opcode w/top 2b 0x3 - Check IcelakeSP Uncore documentation</TD>
</TR>
<TR>
  <TD>22</TD>
  <TD>Just Match on Near Memory Cacheable Accesses - Bit offsets 22 is XORed with bit offset 23. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>23</TD>
  <TD>Just Match on Non Near Memory Cacheable Accesses - Bit offsets 23 is XORed with bit offset 22. No filtering applied if both bits are either 0 or 1</TD>
</TR>
<TR>
  <TD>24</TD>
  <TD>Match on Non-Coherent Requests</TD>
</TR>
<TR>
  <TD>25</TD>
  <TD>Match on ISOC Requests</TD>
</TR>

The events WRITE_NO_CREDITS and READ_NO_CREDITS use the UmaskExt as real extension of the default umask field. Each of the bits corresponds to a memory controller (0-13). The first eight are covered by the bits in umask. The other 6 bits are in the UmaskExt field addressable with the MATCH0 option.

The event LLC_VICTIMS uses the MATCH0 option to differentiate between 'local only' and 'remote only' victims. If nothing is set, 'all' are counted. There are only two settings: MATCH0=0x20 for 'local only' and MATCH0=0x80 for 'remote only'. 

#### Power control unit fixed-purpose counters

The Intel&reg; Icelake X microarchitecture provides measurements of the power control unit (PCU) in the uncore. The description from Intel&reg;:<BR>
<I>
The PCU is the primary Power Controller for the Ice Lake die, responsible for
distributing power to core/uncore components and thermal management. It runs in
firmware on an internal micro-controller and coordinates the socket’s power states.<BR>
<B>Note</B>: Power management is not completely centralized. Many units employ their own power
saving features. Events that provide information about those features are captured in
the PMON bocks of those units. For example, Intel&reg; UPI Link Power saving states and
Memory CKE statistics are captured in the Intel&reg; UPI Perfmon and IMC Perfmon
respectively.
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

The Intel&reg; Icelake X microarchitecture provides measurements of the power control unit (PCU) in the uncore. The description from Intel&reg;:<BR>
<I>
The PCU is the primary Power Controller for the Ice Lake die, responsible for
distributing power to core/uncore components and thermal management. It runs in
firmware on an internal micro-controller and coordinates the socket’s power states.<BR>
<B>Note</B>: Power management is not completely centralized. Many units employ their own power
saving features. Events that provide information about those features are captured in
the PMON bocks of those units. For example, Intel&reg; UPI Link Power saving states and
Memory CKE statistics are captured in the Intel&reg; UPI Perfmon and IMC Perfmon
respectively.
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
The Intel&reg; Icelake X microarchitecture provides measurements of the integrated Memory Controllers (iMC) in the uncore. The description from Intel&reg;:<BR>
<I>The Ice Lake integrated Memory Controller provides the interface to DRAM and
communicates to the rest of the Uncore through the Mesh2Mem block.<BR>
The memory controller also provides a variety of RAS features, such as ECC, memory
access retry, memory scrubbing, thermal throttling, mirroring, and rank sparing.
</I>
The integrated Memory Controllers performance counters are exposed to the operating system through MMIO interfaces. Each memory controller provides a set of fixed counters.

##### Counters


<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MBOX&lt;0-7&gt;FIX</TD>
  <TD>MBOX_CLOCKTICKS</TD>
</TR>
</TABLE>


#### Memory controller general-purpose counters

The Intel&reg; Icelake X microarchitecture provides measurements of the integrated Memory Controllers (iMC) in the uncore. The description from Intel&reg;:<BR>
<I>The Ice Lake integrated Memory Controller provides the interface to DRAM and
communicates to the rest of the Uncore through the Mesh2Mem block.<BR>
The memory controller also provides a variety of RAS features, such as ECC, memory
access retry, memory scrubbing, thermal throttling, mirroring, and rank sparing.
</I>

The integrated Memory Controllers performance counters are exposed to the operating system through MMIO interfaces. Icelake supports up to 8 channels of DDR4 with 2 channels per memory controller.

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

#### Memory controller free-running counters
The Intel&reg; Icelake X microarchitecture provides measurements of the integrated Memory Controllers (iMC) in the uncore. The description from Intel&reg;:<BR>
<I>The Ice Lake integrated Memory Controller provides the interface to DRAM and
communicates to the rest of the Uncore through the Mesh2Mem block.<BR>
The memory controller also provides a variety of RAS features, such as ECC, memory
access retry, memory scrubbing, thermal throttling, mirroring, and rank sparing.
</I>

Besides the general-purpose counters for each memory channel, Intel Icelake X provides free-running counters per memory controller.


##### Counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MDEV&lt;0-3&gt;C0</TD>
  <TD>DDR_READ_BYTES</TD>
</TR>
<TR>
  <TD>MDEV&lt;0-3&gt;C1</TD>
  <TD>DDR_WRITE_BYTES</TD>
</TR>
<TR>
  <TD>MDEV&lt;0-3&gt;C2</TD>
  <TD>PMM_READ_BYTES</TD>
</TR>
<TR>
  <TD>MDEV&lt;0-3&gt;C3</TD>
  <TD>PMM_WRITE_BYTES</TD>
</TR>
<TR>
  <TD>MDEV&lt;0-3&gt;C4</TD>
  <TD>IMC_DEV_CLOCKTICKS</TD>
</TR>
</TABLE>

Mapping between MBOX&lt;0-7&gt;C&lt;0-3&gt; and MDEV&lt;0-3&gt;C&lt;0-4&gt;:

<TABLE>
<TR>
  <TH>MDEV</TH>
  <TH>MBOX</TH>
</TR>
<TR>
  <TD>MDEV0</TD>
  <TD>MBOX&lt;0-1&gt;</TD>
</TR>
<TR>
  <TD>MDEV1</TD>
  <TD>MBOX&lt;2-3&gt;</TD>
</TR>
<TR>
  <TD>MDEV2</TD>
  <TD>MBOX&lt;4-5&gt;</TD>
</TR>
<TR>
  <TD>MDEV3</TD>
  <TD>MBOX&lt;6-7&gt;</TD>
</TR>

#### UPI Link Layer counters

##### Counters
<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>QBOX&lt;0-2&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>QBOX&lt;0-2&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>QBOX&lt;0-2&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>QBOX&lt;0-2&gt;C3</TD>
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

#### M3UPI counters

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
</TABLE>

#### IIO general-purpose counters

##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>TCBOX&lt;0-5&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>TCBOX&lt;0-5&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>TCBOX&lt;0-5&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>TCBOX&lt;0-5&gt;C3</TD>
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
</TABLE>

#### IIO fixed-purpose counters


##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT0</TD>
<TD>IIO_BANDWIDTH_IN_PORT0</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT1</TD>
<TD>IIO_BANDWIDTH_IN_PORT1</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT2</TD>
<TD>IIO_BANDWIDTH_IN_PORT2</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT3</TD>
<TD>IIO_BANDWIDTH_IN_PORT3</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT4</TD>
<TD>IIO_BANDWIDTH_IN_PORT4</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT5</TD>
<TD>IIO_BANDWIDTH_IN_PORT5</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT6</TD>
<TD>IIO_BANDWIDTH_IN_PORT6</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;PORT7</TD>
<TD>IIO_BANDWIDTH_IN_PORT7</TD>
</TR>
</TABLE>

#### IRP general-purpose counters
##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>IBOX&lt;0-5&gt;C1</TD>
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


#### Mesh-2-Memory general-purpose counters
##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>M2M&lt;0-3&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>M2M&lt;0-3&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>M2M&lt;0-3&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>M2M&lt;0-3&gt;C3</TD>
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
  <TD>5 bit hex value</TD>
  <TD>Set bits 24-28 in config register</TD>
  <TD></TD>
</TR>
</TABLE>


#### PCIe general-purpose counters
##### Counters

<TABLE>
<TR>
<TH>Counter name</TH>
<TH>Event name</TH>
</TR>
<TR>
<TD>PBOX&lt;0-5&gt;C0</TD>
<TD>*</TD>
</TR>
<TR>
<TD>PBOX&lt;0-5&gt;C1</TD>
<TD>*</TD>
</TR>
<TR>
<TD>PBOX&lt;0-5&gt;C2</TD>
<TD>*</TD>
</TR>
<TR>
<TD>PBOX&lt;0-5&gt;C3</TD>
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
  <TD>5 bit hex value</TD>
  <TD>Set bits 24-28 in config register</TD>
  <TD></TD>
</TR>
</TABLE>
