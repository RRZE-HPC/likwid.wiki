# Architecture specific notes for Fujitsu A64FX (ARMv8)

## Performance groups

[Fujitsu A64FX Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/arm64fx)

## Events
The input file for the events on Fujitsu A64FX (ARMv8) can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_a64fx_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/A64FX#core-local-counter)
  - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/A64FX#general-purpose-counters)


### Core-local counters
#### General-purpose counters
The Fujitsu A64FX (ARMv8) microarchitecture provides 6 general-purpose counters consisting of a config and a counter register.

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

Currently no options are available for Fujitsu A64FX (ARMv8). All handling is managed by perf_event. The code should work for all variants of the Fujitsu A64FX architecture but some events might not work like the `TOFU` events for the FX700 variant as it does not have the Tofu interconnect.