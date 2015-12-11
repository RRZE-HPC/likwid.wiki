# FAQ

1. Which architectures are supported?
> LIKWID supports a range of x86 CPU architectures but likely not all. We concentrated the development effort on Intel and AMD machines. Almost all architecture code is tested. For a list of architectures see section Architectures or call `likwid-perfctr -i`.

2. Are all hardware events supported?
> LIKWID offers almost all events that are defined in the [Intel&reg; Software Developer System Programming Manual](http://www.intel.com/content/www/us/en/processors/architectures-software-developer-manuals.html), the Intel&reg; Uncore programming guides and the [AMD&reg; BIOS and Kernel Developer’s Guides](http://developer.amd.com/resources/documentation-articles/developer-guides-manuals/). Some may be missing caused by special handling likely with additional registers. But, LIKWID also provides some events that are not documented but we do not guarantee that they count the right stuff.

3. Does LIKWID support Intel's PEBS?
> No, PEBS is an interface that must be initialized at kernel level. Since LIKWID is a user-space tool, there is no possibility to maintain PEBS.

4. Which unit does LIKWID use internally for B, kB, MB, GB?
>As the units imply, you get from one unit to the other by multiplying or dividing it by 1000. E.g. 1kB = 1000B. There is no kiB or MiB possible by now.

5. Does LIKWID support power capping (Intel only)?
> No, by now LIKWID does not support limiting the power consumption of your machine using the RAPL interface. We added some functions but they are not exported because they need to be rechecked.

6. Is LIKWID case-sensitive?
> Yes, all strings are case-sensitive. The only exception are the event options, they are case-insensitive. For upcomming versions we change to case-insensitive for all string parsing where possible.

7. I have given multiple eventsets on the command line but the values are too low? Are they multiplexed?
> LIKWID does not support multiplexing of eventsets. It rotates through its eventset list and measures each for a specific amount of time. The output contains the results of all measurements of that eventset, no interpolation to the complete runtime is done. Since most other tools that support multiplexing use linear interpolation, you can scale the results yourself with `(1.0 - (measurement_time/all_time)) * result`. As you can see, the calculation is pretty simple, but it introduces a high degree of inaccuracy. You cannot know if the operations that were performed during the measurement of the eventset are similar to the operations that were done when measuring another eventset. As a recommendation, perform the interpolation only with Marker API measurements where you know what the application does.

8. Are there plans to port LIKWID to other operating systems?
> We do not really plan to port LIKWID to other operating systems. We come from the HPC world and there the main operating systems base on the Linux kernel. The latest Top500 list contains 13 systems using Unix and 1 system with Microsoft&reg; Windows.

9. Are there plans to port LIKWID to other CPU architectures?
> We would like to port LIKWID to other CPU architectures that support hardware performance measurements but currently there is no time for that and we do not have other architectures than x86 inhouse. We follow the developements and if an architecture gets HPC relevant, we will likely port LIKWID to make it work. The highest probability has ARM and with lower probability we will include SPARC.

10. Do you plan to introduce a graphical frontend for LIKWID?
> No, we do not!

11. Why does the startup of [[likwid-perfctr|likwid-perfctr]] take so long?
> In order to get reliable time measurements, LIKWID must determine the base clock frequency of your CPU. This is done by a measurement loop that takes about 1 second. You can avoid the measurement loop by creating a topology configuration file with [[likwid-genTopoCfg|likwid-genTopoCfg]].

12. What about the security issue found with the MSR device files (CVE-2013-0268)? Can someone use the access daemon to exploit this
> No it is not possible. At the current state, the access daemon only allows accesses to performance counter MSRs and not to MSRs like SYSENTER_EIP_MSR that are used in the exploit. Consequently, the access daemon cannot be used to exploit the security issue CVE-2013-0268.

13. I get messages like "Counter register FOO not supported or PCI device not available", what does it mean?
> Every time an event set is added to LIKWID, it checks whether the registers are accessible. If not, such a message is printed. In most cases, this is not a failure, it is just informing you that the counter will be skipped later at the measurements. It happens more often with the predefined performance groups because they are created for a maximally equipped machine. If your system has e.g. less memory channels than the maximal possible, not all MBOX registers will work but the counts will be valid because the counts of the non-existant register are commonly handled by another register.

14. Likwid reports something like 'ERROR: The selected register XYZ is in use'. What causes this and is the -f/--force option safe?
> Some time ago, Intel release a document Intel PMU sharing guide which lists some checks that should be performed before programming the hardware performance counters. Starting with commit 8efa0ec46a30438e1b85eac3ba31ebe0b7a03303 LIKWID now checks the counters and exits if one of the selected counters is in use. When you set on command line -f or --force or set the environment variable `LIKWID_FORCE`, LIKWID ignores the already running counter and clears it. On Linux system this commonly occurs for the `FIXC0` which is used by the Linux kernel in the NMI watchdog. Until now we havn't seen problems clearing the `FIXC0` counter although used by the NMI watchdog. If you are not sure about that, you can deactivate the NMI watchdog with `sysctl -w kernel.nmi_watchdog=0` until reboot or instantly by writing `kernel.nmi_watchdog = 0` into `/etc/sysctl.conf`.

15. I want to help, were do I start?
> The best way is to talk to us at the [mailing list](http://groups.google.com/group/likwid-users). There are a bunch of small work packages on our ToDo list that can be used as a good starting point for learning how LIKWID works. If you are not a programmer but you have a good idea, let us know and we will discuss it.
