# Objects

In Policies and Objects, define an address object for the inside LAN on both firewalls. I show my configuration for FW10.

Check what you did in the console by using the command show firewall address. This will be long but identify the changes you made.

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

On FW10

```
config firewall address

  edit InsideLan
   set associated-interface port2
   set subnet 192.168.1.0 255.255.255.0
  end
```

On FW11

```
config firewall address
 
  edit InsideLan
   set associated-interface port2
   set subnet 192.168.2.0 255.255.255.0
   end
```
