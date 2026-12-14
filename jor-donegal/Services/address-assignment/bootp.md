---
description: Boot Protocol
---

# BOOTP

The limitations of RARP were immediately obvious and [boot protocol](https://datatracker.ietf.org/doc/html/rfc951) was developed and standardized in 1985 by Croft and Gilmore to mitigate these. IPv4 allows for the use of broadcast addresses at layer 3. A packet can be sent to the address 255.255.255.255 can be used even before the originating node has an IP address. Using a UDP packet resolves the size limitations of an ethernet frame. Because UDP is used, packet loss is managed at the application layer with timeouts and retransmits. The server uses port 67 and the client uses port 68.&#x20;

The message format of BOOTP matched its original purpose, diskless booting. In private cloud modules we cover PXE booting and the specification of boot servers and boot files.

<figure><img src="../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

Now that the protocol operates at layer 3, the capability exists for a single server to offer IP addresses across all the subnets in a local network. The original RFC referred to this as “booting through gateways”. These days we would call a gateway a router and the standard terminology is to assign a helper address to a routed interface pointing at the BOOTP server; this is a relay agent. The syntax of this configuration is manufacturer dependent.&#x20;

Much of the configuration is manual. An administrator creates a table of hosts and assigned IP addresses and configuration parameters. BOOTP is really just a simple database lookup protocol. So why the history lesson? Unbelievably, this is still how we boot in many cases, it is the basis for network booting which is a core technique used in data centres and large enterprise networks.
