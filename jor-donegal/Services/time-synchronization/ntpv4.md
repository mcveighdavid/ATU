---
description: Network Time Protocol
---

# NTPv4

NTP is a protocol designed to synchronize the clocks of computers over a network to a common time base (UTC). NTP is one of the oldest protocols still in use. To be accurate, it calculates a round trip delay time and offset.&#x20;

NTP uses 64-bit timestamps, starting from the year 1900. The timestamp consists of a 32-bit seconds part and a 32-bit fractional second part. Doing the maths, this gives a time scale of 232 seconds (136 years) and a theoretical resolution of 2^−32 seconds (233 picoseconds).&#x20;

I wonder what happens in 2036??&#x20;

NTP normally maintains time to <10ms of a primary reference, but that is very much system and telecommunications dependent.&#x20;

RFC5905-8 establishes the standard NTPv4 for IPv4 and IPv6. NTP uses UDP Port 123 as standard, you will need to know this when configuring firewalls. In real world use, we set up NTP as part of a hierarchical network.

<figure><img src="../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

Stratum 0 is an atomic clock (or a GPS satellite which is in fact an orbiting atomic clock!).&#x20;

Stratum 1 are computers which can directly attach to stratum 0 devices for time synchronization; these are our Internet time servers.&#x20;

Stratum 2 are computers that send NTP requests to Stratum 1 servers. Normally a Stratum 2 computer will reference many Stratum 1 servers and use the NTP algorithm to gather the best data sample, dropping any Stratum 1 servers that seem obviously wrong. Stratum 2 computers will peer with other Stratum 2 computers to provide more stable and robust time for all devices in the peer group. Stratum 2 computers normally act as servers for Stratum 3 or lower NTP requests.

On a production network, we will normally set up an NTP server at the earliest stage in commissioning. Every device on the network will synchronize to this server. We will almost always use a Linux type server for this functionality, for compatibility reasons.&#x20;

Time adjustments will be made gradually, as there may be unintended consequences to step changes in time. If I am setting up a system, I am inclined to synchronise the time before activating any auto-synchronization.&#x20;

* Offset is the difference between the local time at two nodes.&#x20;
* Rate is the frequency at which a clock operates.&#x20;
* Skew is the difference in the frequencies at two nodes.&#x20;
* Drift is the rate at which two synchronized clocks will diverge.
