# Architecture specific notes for Intel Pentium M

## Performance groups

[Intel Pentium M Performance groups](https://github.com/rrze-likwid/likwid/tree/master/groups/pentiumm)


## Events
The input file for the events on Intel Pentium M can be found [here](https://github.com/rrze-likwid/likwid/blob/master/src/includes/perfmon_pm_events.txt). 


## Counters
- [Core-local counters](https://github.com/rrze-likwid/likwid/wiki/PentiumM#core-local-counters)
    - [General-purpose counters](https://github.com/rrze-likwid/likwid/wiki/PentiumM#general-purpose-counters)

### Core-local counters
#### General-purpose counters
The Intel&reg; Pentium M microarchitecture provides 2 general-purpose counters consisting of a config and a counter register.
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
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#edgedetect">edgedetect</A></TD>
  <TD>N</TD>
  <TD>Set bit 18 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#kernel">kernel</A></TD>
  <TD>N</TD>
  <TD>Set bit 17 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD></TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
</TABLE>
