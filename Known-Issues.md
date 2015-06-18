# Known problems

Known issues are always related to the latest stable release.
Please have also a look at the issue tracker about limitations and bugs.

- The Intel Nehalem / Westmere Flop events are executed events. This causes that on all Nehalem processors the flop events overcount by about 5%
- The Intel SandyBridge / IvyBridge Flop events are highly overcounting as soon as the required data is not in L1 cache. Do not trust them.
- The likwid-agent application in 4.0.0 is experimental. 