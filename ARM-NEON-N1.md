# Architecture specific notes for ARM Neoverse N1 (ARMv8)
The only known implementation of this architecture is currently AWS Graviton 2.

## Performance groups

[ARM Neoverse N1 Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/arm8_n1)

## Events
The input file for the events on ARM Neoverse N1 (ARMv8) can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_neon1_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/ARM-NEON-N1#core-local-counter)
  - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/ARM-NEON-N1#general-purpose-counters)


### Core-local counters
#### General-purpose counters
The ARM Neoverse N1 (ARMv8) microarchitecture provides 6 general-purpose counters consisting of a config and a counter register.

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

Currently no options are available for ARM Neoverse N1 (ARMv8). All handling is managed by perf_event.