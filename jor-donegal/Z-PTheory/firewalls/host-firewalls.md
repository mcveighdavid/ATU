# Host Firewalls

### Linux and UNIX <a href="#linux-and-unix" id="linux-and-unix"></a>

There has been a history of incremental development of firewall technology for Linux and UNIX, I will leave you to read this history in your own time. The architecture has a netfilter kernel module which is very efficient and a user space module for configuration. The simplest firewall will have a secure interface which we call inside, and a high-risk interface which we call outside.

Over the years I have used **ipfirewall**, **ipchains**, **iptables** and now **ufw**. Early firewalls had simple rules which could be pseudocoded as:

```
allow packets from 192.168.1.0/24 to 192.168.255.0/24
```

The rules were not very granular and completely missed the fact that TCP sessions require a response from outside to inside. To allow for TCP sessions initiated from the inside interface, required a firewall to maintain a state table. These are called stateful routers and we first got this technology with iptables.

### Windows <a href="#windows" id="windows"></a>

A firewall was integrated into Windows from Windows XP service Pack 2. It is actually pretty good and has three profiles, private, public, and domain. It also allows for rules on applications and ports.
