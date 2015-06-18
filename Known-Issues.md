# Known problems

Known issues are always related to the latest stable release.
Please have also a look at the issue tracker about limitations and bugs.

- The Intel Nehalem / Westmere Flop events are executed events. This causes that on all Nehalem processors the flop events overcount by about 5%
- The Intel SandyBridge / IvyBridge Flop events are highly overcounting as soon as the required data is not in L1 cache. Do not trust them.
- The likwid-agent application in 4.0.0 is experimental. It assumes that gmetric has the --group option (version 3.2.0 or later). Socket-wide counters are read only for the first socket. Spaces in metric names. If you want to use it, take src/applications/likwid-agent.lua from the master branch and copy it to your source tree before installing.