# Routing Protocols

We have dynamic routing for IPv6, as you would expect.

## RIPng&#x20;

There is a version of RIP which is compatible with IPv6, [RIPng](https://datatracker.ietf.org/doc/html/rfc2080) and it has all the disadvantages of RIPv2 for IPv4. UDP port 521 is used and you enable RIP on a per interface basis.

## OSPFv3&#x20;

OSPF supports IPv6 from [v3](https://www.rfc-editor.org/rfc/rfc5340.html), the packet structure has been modified to remove and dependence on IPv4 addresses. There are new Link State Advertisements (LSAs).&#x20;

## BGP&#x20;

[BGPv4](https://datatracker.ietf.org/doc/html/rfc4271) is the most recent revision and dates from 2006. It was intended to be independent of the address family it is used with.
