# Architecture specific notes for AMD Interlagos

## Performance groups


[AMD Interlagos Performance groups](https://github.com/rrze-likwid/likwid/tree/master/groups/interlagos)


## Events
The input file for the events on AMD K8 can be found [here](https://github.com/rrze-likwid/likwid/blob/master/src/includes/perfmon_interlagos_events.txt). 

## Counters

- [Core-local counters](https://github.com/rrze-likwid/likwid/wiki/Interlagos#core-local-counters)
    - [General-purpose counters](https://github.com/rrze-likwid/likwid/wiki/Interlagos#general-purpose-counters)
- [Socket-wide counters](https://github.com/rrze-likwid/likwid/wiki/Interlagos#socket-wide-counters)
    - [Northbridge general-purpose counters](https://github.com/rrze-likwid/likwid/wiki/Interlagos#northbridge-general-purpose-counters)

### Core-local counters
#### General-purpose counters
The AMD&reg; Interlagos microarchitecture provides 6 general-purpose counters consiting of a config and a counter register.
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
  <TD>*</TD>
</TR>
<TR>
  <TD>PMC5</TD>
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
  <TD>The value for threshold can range between 0x0 and 0x1F</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
</TABLE>

#### Northbridge general-purpose counters
The AMD&reg; Interlagos microarchitecture provides 4 general-purpose counters for the Northbridge consisting of a config and a counter register.
##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>UPMC0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>UPMC1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>UPMC2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>UPMC3</TD>
  <TD>*</TD>
</TR>
</TABLE>
