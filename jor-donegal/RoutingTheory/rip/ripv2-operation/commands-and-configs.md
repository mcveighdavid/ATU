# Commands and Configs

## Network &#x20;

On CISCO routers, the networks command specifies which networks RIP routing commands will be sent and received on. RIP will not work without these commands. Do not include subnet information, the format is network 172.26.0.0 where the IP address is specified. On HP equipment I have tested, you specify the interface on which RIP will be sent and received on. Althgou the RIP protocol is standardized, the way it is configured is not.&#x20;

## Timers&#x20;

The timers command has the format;&#x20;

**timers basic** <mark style="color:red;">**update**</mark> <mark style="color:green;">**invalid**</mark> <mark style="color:blue;">**holddown**</mark> <mark style="color:purple;">**flush**</mark>&#x20;

* <mark style="color:red;">**Update**</mark> is the rate at which updates are sent.&#x20;
* <mark style="color:green;">**Invalid**</mark> is the interval of time after which a route is declared invalid, and should be >= Update \* 3.&#x20;
* <mark style="color:blue;">**Holddown**</mark> is the interval during which routing information regarding better paths is suppressed.&#x20;
* <mark style="color:purple;">**Flush**</mark> is the amount of time that must pass before the route is removed, and should be >= Invalid + Holddown.&#x20;

## No auto-summary &#x20;

The no auto-summary command is critical is RIP is used on a modern network. RIP dates to a time when all network were classful networks. Whenever RIP sees a subnet, it assumes the entire classful network can be found through the same route. For example, suppose a route is advertised to the subnet 172.16.1.0/24. This is the same as a class C but is part of a class B address space. By default, RIP will create a route for 172.16.0.0/16 to whatever is advertising 172.16.1.0/24. To override this behaviour, use the no auto-summary command.&#x20;

## Default-Information Originate

If there were many routers on this network and Router10 was at head office, I could set default-information originate and this would cause Router10 to advertise itself as the gateway of last resort. On this network, the path to the Internet is via the VMWare NAT/Router which does not have RIP. Therefore, I also added a default route to Router10.

```
ip route 0.0.0.0 0.0.0.0 192.168.238.2
```

## IP Summary Address

Its always good to keep routing tables small if possible, but we cannot specify subnet masks in the router RIP command. We can however specify them on a per-interface basis.
