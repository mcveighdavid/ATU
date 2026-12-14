# Timing on Automation Networks

Where precise time is required, for example in networked power substations, there are alternative protocols with higher accuracy. Do a brief search on Precision Time Protocol (PTP) IEEE 1588v2 and understand its purpose. PTP is based on International Atomic Time (TAI) and should give <1µs synchronization on a LAN.

IEEE 1588 version 2.1 was published in 2020 and is the most current iteration of a standard which allows distributed systems to synchronise time to sub-microsecond accuracy, over frame or packet networks. The standard describes PTP clock types in a hierarchical distributed system. A clock domain is a grouping of PTP instances all synchronized to the same grandmaster clock, identified by a domain number (0-255) and an sdoId (0-4095), where legal values are specified in the standard, Table 2.&#x20;

Profile identifiers are not part of the IEEE1588v2 protocol, issues could exist if different profiles were used in the same PTP domain. The sdoId may be used for isolation of profiles. Synchronization requires Time of Day (ToD) offset correction and frequency correction between master and slave clocks. To achieve synchronization, it is necessary to align the phase of the oscillators in the two clocks. 

Read the original paper for more detail on topology.

This content extracted from:&#x20;

O'Raw, J., Laverty, D. and McFadden, D., 2023, August. Precision Time Protocol (PTP) Using LinuxPTP on Single Board Computers. In _2023 58th International Universities Power Engineering Conference (UPEC)_ (pp. 1-5). IEEE.
