# Architecture specific notes for AMD K17 (Zen)
## Performance groups

The following performance groups are partly based on the report by AMD fellow Paul J. Drongowski: Basic Performance Measurements for AMD Athlon™ 64, AMD Opteron™ and AMD Phenom™ Processors.
The groups are mainly copied from the AMD K16 (Kabini) architecture.

[AMD Kabini Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/zen)

## Events
The input file for the events on AMD Zen can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_zen_events.txt). 

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#core-local-counters)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#general-purpose-counters)
- [Cache-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#cache-wide-counters)
    - [L2 general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#l2-general-purpose-counters)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#socket-wide-counters)
    - [Northbridge general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/Zen#northbridge-general-purpose-counters)

### Core-local counters
#### General-purpose counters
The AMD&reg; Zen microarchitecture provides 4 general-purpose counters consisting of a config and a counter register.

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
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#threshold0xxxxx">threshold</A></TD>
  <TD>8 bit hex value</TD>
  <TD>Set bits 24-31 in config register</TD>
  <TD>The value for threshold can range between 0x0 and 0x3</TD>
</TR>
<TR>
  <TD><A HREF="https://github.com/RRZE-HPC/likwid/wiki/DescOptions#invert">invert</A></TD>
  <TD>N</TD>
  <TD>Set bit 23 in config register</TD>
  <TD></TD>
</TR>
</TABLE>

### Cache-wide counters
#### L2 general-purpose counters
The AMD&reg; Zen microarchitecture provides 4 general-purpose counters for measuring L2 cache events. They consist of a config and a counter register.
##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>CPMC0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC2</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>CPMC3</TD>
  <TD>*</TD>
</TR>
</TABLE>


### Socket-wide counters
#### Northbridge general-purpose counters
The AMD&reg; Zen microarchitecture provides 4 general-purpose counters for the Northbridge consiting of a config and a counter register.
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
