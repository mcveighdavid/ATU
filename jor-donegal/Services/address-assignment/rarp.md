---
description: Reverse Address Resolution Protocol
---

# RARP

In the early days of these protocols, the problem of assigning IP addresses to diskless workstations arose. In this case, no mechanism existed to statically assign IP addresses. Originally, the protocol designers created the Reverse Address Resolution Protocol (RARP) to obtain an IP address. This protocol used a broadcast ethernet frame with a frame type equal to 0x 8035 and a 28-octet message. The source address is encapsulated in the ethernet frame and an authorised RARP server will respond.&#x20;

Full details of RARP can be found in the original [RFC](https://datatracker.ietf.org/doc/html/rfc903). A complimentary RFC describes how to boot workstations using [TFTP](https://datatracker.ietf.org/doc/html/rfc906). If you check these references, they come from the early 1980s. They are of their time when an enterprise network was a single broadcast domain. The protocol supports only a minimal exchange of information and an ethernet frame has a fixed maximum size.
