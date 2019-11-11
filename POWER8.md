# Architecture specific notes for IBM&reg; POWER8

## Performance groups


[IBM&reg; POWER8 Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/power8)

## Events
The input file for the events on IBM&reg; POWER8 can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_power8_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/POWER8#core-local-counter)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/POWER8#general-purpose-counters)


### Core-local counters


#### General-purpose counters
The IBM&reg; POWER9 microarchitecture provides 4+2 general-purpose counters consisting of a config and a counter register. Additionally, there are two registers marked as general-purpose but they are fixed to specific events (like the fixed-purpose counters of Intel&reg; systems). Be aware that IBM names the counters PMC1-PMC6 while LIKWID uses PMC0-PMC5.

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
  <TD>PM_RUN_INST_CMPL</TD>
</TR>
<TR>
  <TD>PMC5</TD>
  <TD>PM_RUN_CYC</TD>
</TR>
</TABLE>
<H3>Available Options</H3>
<P>No options<P>