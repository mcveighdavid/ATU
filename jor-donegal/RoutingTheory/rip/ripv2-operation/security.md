# Security

Cisco uses a concept called neighbour authentication to verify communications from devices like routers and RIPv2 should be configured with this. There is a plain text version and one using MD5 authentication. Unfortunately, the MD5 implementation is very weak, this is poor security. They have a concept called a key-chain, which allows keys to be preloaded in a sequence and these keys rotate based on specified lifetimes.&#x20;

Still terrible security!&#x20;

Most of us set up RIP completely on a test bed and then add security. You may not be able to do that in a working environment (and I wouldn’t try it in an ISP!). To create a key chain

```
key chain JOR
 key 1
   key-string Passw0rd
   accept-lifetime 18:00:00 Mar 3 2018 17:59:00 Apr 3 2018
   send-lifetime 18:00:00 Mar 3 2018 17:59:00 Apr 3 2018
 key 2
   key-string Passw0rd2
   accept-lifetime 18:00:00 Mar 3 2018 duration 2600000
   send-lifetime 18:00:00 Mar 3 2018 duration 2600000

```

Note that on key 1, I specified the days the key is valid in a to-from format, from 18:00:00 on March 3rd 2018 to 17:59:00 on April 3rd 2018.&#x20;

On key 2, I specified similar information but in a duration format; 2,600,000 seconds is a month in round figures. From 18:00:00 on March 3rd 2018 for a duration 2600000 or around a month.&#x20;

We now add security to the interface for 192.168.2.0/24 on router10 and 11.

```
interface GigabitEthernet2
 ip address 192.168.2.10 255.255.255.0
 ip rip authentication mode MD5
 ip rip authentication key-chain JOR
```

And on router11.

```
interface GigabitEthernet1
 ip address 192.168.2.11 255.255.255.0
 ip rip authentication mode MD5
 ip rip authentication key-chain JOR
```

I have emphasised many times that time synchronization must be set up as one of the initial tasks in configuring any network equipment. Can you see why that might have significance here?
