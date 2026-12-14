---
description: Global Unicast Addresses
---

# GUA

Addresses have scope.

_Global Unicast Addresses_ (GUA) are similar to IPv4 public unicast addresses.&#x20;

At the moment, 2001::/16 is used for global unicast, pretty much the entire IPv6 Internet!&#x20;

This network space is distributed amongst the regional internet registries (RIRs) and local internet registries (LIRs) and then to ISPs.&#x20;

For example, the ISP for Irish research and education is HEANet and they have 2001:770::/32.&#x20;

Clients are typically allocated /48 prefixes and ATU Letterkenny has 2001:770:3c::/48

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

If all subnets are /64, this leaves every client with 2^16 or 65,536 subnets.&#x20;

To make routing simple and hierarchical, this will normally be allocated as something like;

* Site (4-bits)
* Building (4-bits)
* Subnet (8-bits)

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

This design was from the early 2000, ATU Letterkenny was LYIT at the time!
