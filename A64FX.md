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

Fujitsu published an [errata document](https://github.com/fujitsu/A64FX/blob/master/doc/A64FX_PMU_Events_Errata_1.0.pdf) but since the link can change:
| Event | Correction | 
|-------|------------|
|`L2D_CACHE_REFILL` | `L2D_CACHE_REFILL - L2D_SWAP_DM - L2D_CACHE_MIBMCH_PRF` |
|`L2D_CACHE_REFILL_DM` | `L2D_CACHE_REFILL_DM - L2D_SWAP_DM` |
|`L2D_CACHE_REFILL_PRF` | `L2D_CACHE_REFILL_PRF - L2D_CACHE_MIBMCH_PRF` |
|`L2_MISS_COUNT` | `L2_MISS_COUNT - L2D_CACHE_SWAP_LOCAL - L2_PIPE_COMP_PF_L2MIB_MCH`

Despite the `PMC` counters are specific for each hardware thread, some events can only be counted on a CMG basis:
- `L2_MISS_WAIT`
- `L2_MISS_COUNT`
- `L2_PIPE_VAL`
- `L2_PIPE_COMP_ALL`
- `L2_PIPE_COMP_PF_L2MIB_MCH`
- `L2D_CACHE_SWAP_LOCAL`
- `EA_L2`
- `EA_MEMORY`
- `BUS_READ_TOTAL_TOFU`
- `BUS_WRITE_TOTAL_TOFU`
- `BUS_READ_TOTAL_MEM`
- `BUS_WRITE_TOTAL_MEM`
- `BUS_READ_TOTAL_PCI`
- `BUS_WRITE_TOTAL_PCI`
- `BUS_WRITE_TOTAL_CMG0`
- `BUS_WRITE_TOTAL_CMG1`
- `BUS_WRITE_TOTAL_CMG2`
- `BUS_WRITE_TOTAL_CMG3`