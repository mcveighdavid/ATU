---
description: Dynamic Host Configuration Protocol
---

# DHCP

BOOTP was very usable, but lacks some dynamic capabilities, the ability to assign IP addresses from a pool and reclaim them when they are no longer required. The original RFC had errors and was quickly replaced.

RFC 2131, 1997 is the current standard for IPv4 networks. Ralph Droms was heavily involved in the creation of DHCP and his book, “The DHCP Handbook, Second Edition”, is published by SAMS. DHCP is a critical basic service for LANs and you need to be very familiar with it.

From the release of Windows 95, Microsoft have included a DHCP client. Prior to this, support was hit and miss.

The Internet Systems Consortium (ISC) are responsible for the reference architecture of DHCP and give us the [following terminology](https://www.isc.org/dhcp/).

1. A DHCP server receives clients’ requests and replies to them.
2. A DHCP client sends configuration requests to the server.
3. A DHCP relay agent passes DHCP requests from one LAN to another so that there need not be a DHCP server on every LAN.

DHCP servers assign IP addresses based on a lease. The host keeps the IP address for the duration of the lease. If the lease expires, the client may not use that IP address. To prevent disruption, clients periodically attempt to renew the lease prior to expiry. Lease duration can be tuned at the server. For example, in a coffee shop with Internet support it would be appropriate to have a lease length of one hour. In an office with static fixed computers, we normally assign an eight day lease.&#x20;

If a network needs to be renumbered, this is completely transparent to the hosts on that network. Custom configuration information can be passed via DHCP. For exam, some VoIP systems pass information relating to their configuration servers via DHCP.

Experienced administrators developed kludged solutions to make DHCP more reliable. Most DHCP software did not readily support redundant servers. In active directory, from Windows Server 2012 onwards, redundancy is a standard feature. There are four steps to assigning an IP address via DHCP. The following pages present Wireshark captures from arbitrary nodes on my network.
