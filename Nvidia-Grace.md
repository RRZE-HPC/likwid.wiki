# Architecture specific notes for Nvidia Grace

All event and counter handling is managed by perf_event. Nvidia uses a different approach to provide the available perf_event units. If you have a GraceGrace system, there are, for example, two SCF units, one for each socket. This is different to other system where you commonly have one unit covering both sockets. LIKWID handles that internally in its perf_event backend by selecting the right unit for the socket.

## Performance groups

[Nvidia Grace Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/nvidia_grace)

## Events
The input file for the events on Nvidia Grace can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_nvidiagrace_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#core-local-counter)
  - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#general-purpose-counters)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#socket-wide-counters)
  - [Scalable-Coherency-Fabric (SCF) counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#scalable-coherency-fabric-scf-counters)
  - [CNVLINK counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#cnvlink-counters)
  - [Chip-to-Chip NVLINK (C2C0) counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#chip-to-chip-nvlink-c2c0-counters)
  - [Chip-to-Chip NVLINK (C2C1) counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#chip-to-chip-nvlink-c2c1-counters)
  - [PCIe counters](https://github.com/RRZE-HPC/likwid/wiki/Nvidia-Grace#pcie-counters)

### Core-local counters
#### General-purpose counters
The Nvidia-Grace microarchitecture provides 6 general-purpose counters consisting of a config and a counter register.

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

### Socket-wide counters
#### Scalable-Coherency-Fabric (SCF) counters

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>SCF0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCF1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCF2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCF3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCF4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCF5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SCFFIX</TD>
  <TD>CYCLES</TD>
</TR>
</TABLE>

#### CNVLINK counters

**Multi socket Grace-Hopper Only**

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CNV0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNV1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNV2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNV3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNV4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNV5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CNVFIX</TD>
  <TD>CYCLES</TD>
</TR>
</TABLE>


#### Chip-to-Chip NVLINK (C2C0) counters


<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>NV0C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0C3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0C4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0C5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV0FIX</TD>
  <TD>CYCLES</TD>
</TR>
</TABLE>

#### Chip-to-Chip NVLINK (C2C1) counters

**Grace-Hopper Only**

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>NV1C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1C3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1C4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1C5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>NV1FIX</TD>
  <TD>CYCLES</TD>
</TR>
</TABLE>


#### PCIe counters


<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>PCIE0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIE1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIE2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIE3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIE4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIE5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>PCIEFIX</TD>
  <TD>CYCLES</TD>
</TR>
</TABLE>

