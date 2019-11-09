# Architecture specific notes for IBM&reg; POWER9

## Performance groups


[IBM&reg; POWER9 Performance groups](https://github.com/RRZE-HPC/likwid/tree/master/groups/power9)

## Events
The input file for the events on IBM&reg; POWER9 can be found [here](https://github.com/RRZE-HPC/likwid/blob/master/src/includes/perfmon_power9_events.txt).

## Counters
- [Core-local counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#core-local-counter)
    - [General-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#general-purpose-counters)
- [Socket-wide counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#socket-wide-counter)
    - [Memory controller general-purpose counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#memory-controller-general-purpose-counters)
    - [Xlink interface counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#xlink-interface-counters)
    - [PowerBus interface counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#powerbus-interface-counters)
    - [Memory controller synchronous counters](https://github.com/RRZE-HPC/likwid/wiki/POWER9#memory-controller-synchronous-counters)

### Core-local counters


#### General-purpose counters
The IBM&reg; POWER9 microarchitecture provides 4 general-purpose counters consisting of a config and a counter register. Additionally, there are two registers marked as general-purpose but they are fixed to specific events (like the fixed-purpose counters of Intel&reg; systems). Be aware that IBM names the counters PMC1-PMC6 while LIKWID uses PMC0-PMC5. Events like PM_PMCx_OVERFLOW are adapted accordingly.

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


##### Available Options
No options provided for IBM&reg; POWER9 core-local general-purpose counters



### Socket-wide counters

#### Memory controller general-purpose counters
The IBM&reg; POWER9 microarchitecture provides 4 counters per memory channel.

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
No options provided for IBM&reg; POWER9 memory controller general-purpose counters.


#### Xlink interface counters
The IBM&reg; POWER9 microarchitecture provides 32 counters for all three Xlink interfaces. LIKWID reduced it to 3 per interface. The names QBOX originates from Intel&reg;'s QPI.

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
</TABLE>

##### Available Options
No options provided for IBM&reg; POWER9 Xlink interface counters.

#### PowerBus interface counters
The IBM&reg; POWER9 microarchitecture provides 32 counters for the PowerBus (SMP Interconnect). LIKWID reduces it to 3 counters. The names SBOX originates from Intel&reg; architectures.

##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>SBOX0C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX0C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>SBOX0C2</TD>
  <TD>*</TD>
</TR>

</TABLE>

##### Available Options
No options provided for IBM&reg; POWER9 Xlink interface counters.



#### Memory controller synchronous counters
The IBM&reg; POWER9 microarchitecture provides some counters for the Memory controller synchronous. LIKWID reduces it to 3 counters per port pair (0+1 and 2+3).

##### Counters
<TABLE>
<TR>
  <TH>Counter name</TH>
  <TH>Event name</TH>
</TR>
<TR>
  <TD>BBOX&lt;0-1&gt;C0</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>BBOX&lt;0-1&gt;C1</TD>
  <TD>*</TD>
</TR>
<TR>
  <TD>BBOX&lt;0-1&gt;C2</TD>
  <TD>*</TD>
</TR>

</TABLE>

##### Available Options
No options provided for IBM&reg; POWER9 Memory controller synchronous counters.