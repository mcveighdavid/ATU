# RIPv2 Operation

I built the following simple network in VMWare Workstation to evaluate RIP. The Test VM was Windows running Wireshark.

<figure><img src="../../.gitbook/assets/image (72).png" alt=""><figcaption></figcaption></figure>

The following were the main items configured router10.&#x20;

```
hostname Router10
interface GigabitEthernet1
 ip address 192.168.1.10 255.255.255.0

interface GigabitEthernet2
 ip address 192.168.2.10 255.255.255.0

interface GigabitEthernet3
 ip address 192.168.238.10 255.255.255.0
 ip rip authentication mode MD5
 ip rip authentication key Passw0rd


ip route 0.0.0.0 0.0.0.0 192.168.238.2

router rip
 version 2
 network 192.168.1.0
 network 192.168.2.0
 timers basic 5 15 15 30
 default-information originate
 no auto-summary

```

And on Router11

```
hostname Router11

interface GigabitEthernet1
 ip address 192.168.1.10 255.255.255.0
  
router rip
 version 2
 network 192.168.2.0
 timers basic 5 15 15 30
 no auto-summary

```

## Unexpected Results&#x20;

During one live e-delivery demonstration, I brought down the LAN that my workstation was on, whilst on an e-delivery session. On examination, my RIP routes for my simulated environment had leaked out onto the LAN!&#x20;

I had originally included the network 192.168.238.0/24 in my router rip command on Router10. This caused Router10 to advertise the default route via its RIP advertisements on 224.0.0.9. Much to my surprise, the NAT router in VMWare forwarded those packets to the external LAN, which was RIP based.&#x20;

BOOM!&#x20;

The key lesson here is when building simulations, make sure there is no chance of potentially disruptive packets leaking from the demonstration. Using a host-only network might have been safer.
