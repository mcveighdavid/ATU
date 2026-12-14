# Policy

Set up a simple policy to allow any client on the inside LAN of both firewalls to egress to outside. I show my configuration for FW10. Check what you did in the console by using the command **show firewall policy**.&#x20;

This will be long but identify the changes you made.

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

On both FW10 and FW11

```
config firewall policy
 edit 1
  set name Inside->Outside
  set srcintf port2
  set dstintf port1
  set srcaddr InsideLan
  set dstaddr all
  set action accept
  set schedule always
  set service ALL
  set nat enable
next
end
```
