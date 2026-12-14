---
description: Routing Information Protocol
---

# RIP

We have already examined static routing and by now you should understand that despite being useful, it does not scale. Once a network has multiple routers, we need a dynamic routing protocol.&#x20;

The simplest and oldest of these is the _Routing Information Protocol_ (RIP). Xerox's Palo Alto Research Centre (PARC) were an amazing early player in technology, getting everything right except the commercial exploitation of their developments; this was the laboratory that developed Ethernet! PARC created a higher layer protocol to run on Ethernet called the Xerox PARC Universal Protocol (PUP). PUP required a routing protocol, so Xerox created a protocol called the Gateway Information Protocol (GWINFO). This was later renamed the Routing Information Protocol and used as part of the Xerox Network System (XNS) protocol suite. RIP was adapted for use in the Berkeley Standard Distribution (BSD) of the UNIX operating system. RIP first appeared in BSD version 4.2 in 1982 as the UNIX program _routed_ (route daemon). When the Institutes of Technology (then RTCs) received their first internet links in the early 1990s, they were based on 64KB lease lines and clunky routers running RIP. RIP was widely deployed and became the industry standard for internal routing protocols. It was used both for TCP/IP and other protocol suites. It is however very limited for reasons we shall see later. It is still used in a handful of contexts.

1. Small networks with a limited number of routers and simple topologies.
2. Networks using inexpensive switches where RIP has been included for free.
3. The edge of ISP networks, where the customer premises equipment (CPE) is not capable of running more advanced protocols. There are three versions of RIP. The original RIPv1 dates from 1988 and from a modern perspective, should not be used. I’m not going to cover it much further here, other than to say that when you enable RIP on a CISCO device, it will default to RIPv1. You should ensure if you are using RIP, that you explicitly set it to v2, otherwise you will get unexpected results. Unless otherwise stated, whenever I refer to RIP in this document, I mean RIPv2! There are a wide variety of RIP-like protocols, the concept goes back to academic publications in the 1950s. For reference, check Cisco’s IGP and EGRP protocols. These are all interior gateway protocols (IGPs). They are simple, distance vector protocols using hops as the metric. RIP has a maximum of 16 hops after which packets will be dropped. It has a poor time to converge and poor scalability.

RIP v.1 was standardized by RFC1058 (1988), prior to this there were many RIP-like versions, none of which were fully compatible. It worked for classful routing only, there was no support for VLSM and no support for router authentication. It used UDP port 520 and broadcasted a request message every 30 seconds. On receipt of a request message, any neighbouring router dispatched a response message with their entire routing table. I have not seen RIPv1 used in this millennium.&#x20;

RIP v.2 was published as RFC1388 (1993) and standardized as RFC2453 in 1998. It does support VLSM/CIDR and MD5 authentication, this is still a very usable protocol for small networks. RIPv2 uses the multicast address 224.0.0.9 to distribute its routing table. A quote from the RFC fully describes its place, better than anything I can write.&#x20;

_“With the advent of OSPF and IS-IS, there are those who believe that RIP is obsolete. While it is true that the newer IGP routing protocols are far superior to RIP, RIP does have some advantages. Primarily, in a small network, RIP has very little overhead in terms of bandwidth used and configuration and management time. RIP is also very easy to implement, especially in relation to the newer IGPs.”_&#x20;

The RFC also states the limitations of the protocol quite succinctly.&#x20;

_“The protocol is limited to networks whose longest path (the network's diameter) is 15 hops. The designers believe that the basic protocol design is inappropriate for larger networks.”_&#x20;

It clarifies problems which may occur which the protocol will be unable to resolve.&#x20;

_"The protocol depends upon "counting to infinity" to resolve certain unusual situations. If the system of networks has several hundred networks, and a routing loop was formed involving all of them, the resolution of the loop would require either much time (if the frequency of routing updates were limited) or bandwidth (if updates were sent whenever changes were detected). Such a loop would consume a large amount of network bandwidth before the loop was corrected. We believe that in realistic cases, this will not be a problem except on slow lines. Even then, the problem will be fairly unusual, since various precautions are taken that should prevent these problems in most cases.”_&#x20;

Finally, it clarifies the limitations of using hop counts as a metric.&#x20;

_“This protocol uses fixed "metrics" to compare alternative routes. It is not appropriate for situations where routes need to be chosen based on real-time parameters such a measured delay, reliability, or load. The obvious extensions to allow metrics of this type are likely to introduce instabilities of a sort that the protocol is not designed to handle.”_&#x20;

RIPng was standardized as RFC2080 (1997) specifically to support IPv6. It uses UDP port 521. I have never seen this protocol used.
