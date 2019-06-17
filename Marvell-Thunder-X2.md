# Architecture specific notes for Marvell&reg; Thunder X2 (ARMv8)

Currently no options are available for Marvell&reg; Thunder X2 (ARMv8). All handling is managed by perf_event.

## Performance groups

[Marvell&reg; Thunder X2 Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/arm8_tx2)

## Events
The input file for the events on Marvell&reg; Thunder X2 (ARMv8) can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_cavtx2_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/ARM-A57#core-local-counter)
  - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/ARM-A57#general-purpose-counters)
- [Socket-local counters](https://github.com/RRZE-HPC/likwid/wiki/ARM-A57#socket-local-counter)
  - [Last-level-cache counters](https://github.com/RRZE-HPC/likwid/wiki/Marvell-Thunder-X2#last-level-cache-counters)
  - [DDR4 Memory Controller (DMC) counters](https://github.com/RRZE-HPC/likwid/wiki/Marvell-Thunder-X2#ddr4-memory-controller-counters-dmc-counters)
  - [Marvell Coherent Processor Interconnect (CCPI) counters](https://github.com/RRZE-HPC/likwid/wiki/Marvell-Thunder-X2#marvell-coherent-processor-interconnect-ccpi-counters)


### Core-local counters
#### General-purpose counters
The Marvell&reg; Thunder X2 (ARMv8) microarchitecture provides 6 general-purpose counters, similar to default ARM&reg; A57, consisting of a config and a counter register.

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


### Socket-local counters
#### Last-level-cache counters
The Marvell&reg; Thunder X2 (ARMv8) microarchitecture has a last level cache compared to reference implementations of ARMv8. 

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CBOX&lt;0,1&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0,1&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0,1&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CBOX&lt;0,1&gt;C3</TD>
  <TD>*</TD>
</TR>
</TABLE>

#### DDR4 Memory Controller (DMC)
In the Marvell&reg; Thunder X2 (ARMv8) microarchitecture each CPU socket is equipped with two memory controllers. Each controller provides 4 counters.

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>MBOX&lt;0,1&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0,1&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0,1&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>MBOX&lt;0,1&gt;C3</TD>
  <TD>*</TD>
</TR>
</TABLE>


#### Marvell Coherent Processor Interconnect (CCPI) counters
The Marvell&reg; Thunder X2 (ARMv8) microarchitecture connects CPU sockets with the CCPI interconnect. There are two endpoints per CPU socket, each providing 8 counters.

<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C3</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C4</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C5</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C6</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX&lt;0,1&gt;C7</TD>
  <TD>*</TD>
</TR>
</TABLE>