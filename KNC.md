# Architecture specific notes for Intel&reg; Xeon Phi

If you want to use LIKWID on a Xeon Phi you have to use set MIC as COMPILER in config.mk.
This build of LIKWID will not be binary compatible with other X86 processors.
To use LIKWID you have to turn of power management on the MIC. LIKWID relies on
RDTSC being used for wallclock time. On the MIC this is only given if power
management is turned off. This can be configured in
/etc/sysconfig/mic/default.conf.
Moreover, you have to set the RPATH variable in make/include_MIC.mk to point to
the Intel libraries libimf.so, libiomp*.so. Since the likwid-lua executable needs
to be set suid-root, the LD_LIBRARY_PATH is ignored at its startup. Also the executable
that should be measured with likwid-perfctr must have correct rpath settings.

At the end of this file the power management is configured. The following
configuration worked:

```
PowerManagement "cpufreq_off;corec6_off;pc3_off;pc6_off"
```
## Performance groups


[Intel&reg; Xeon Phi Performance groups](https://github.com/rrze-likwid/likwid/tree/master/groups/phi)

## Events
The input file for the events on Intel&reg; Xeon Phi can be found [here](https://github.com/rrze-likwid/likwid/blob/master/src/includes/perfmon_phi_events.txt). 

## Counters

- [Core-local counters](https://github.com/rrze-likwid/likwid/wiki/KNC#core-local-counters)
    - [General-purpose counters](https://github.com/rrze-likwid/likwid/wiki/KNC#general-purpose-counters)

### Core-local counters
#### General-purpose counters
The Intel&reg; Xeon Phi microarchitecture provides 2 general-purpose counters consisting of a config and a counter register.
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
  <TD><A HREF="https://github.com/rrze-likwid/likwid/wiki/DescOptions#anythread">anythread</A></TD>
  <TD>N</TD>
  <TD>Set bit 21 in config register</TD>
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
