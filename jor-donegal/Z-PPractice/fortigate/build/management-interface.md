# Management Interface

Now we have a new firewall with management access to its external interface: what could possibly go wrong?&#x20;

We need to minimise the attack surface and we will never allow management access through an Internet facing interface. It is normal to have an isolated management network, and normally there will be no gateway from this network. You need to physically plug a computer into a port in this VLAN to do any management tasks. Remote attack is much more difficult.

First I need to decide, what do I call the firewall, what will the last octet be on the networks it services? From my previous notes, you know that I pick a number from 1-254 and name my routers for that? I'm going to apply the same rules here, one of my firewalls will be FW254, the other FW253.&#x20;

I start my LAN routers as 1, 2, 3 and make my VRRP/HSRP gateway .20 by convention. I'm going to start my firewalls from the other end. I'll call this FW254.

## Hostname

We need to set the hostname.&#x20;

In the Web interface, go to Dashboard->Status and click on Hostname in the System Information panel. Select to **Configure Settings**.

<figure><img src="../../../.gitbook/assets/Screenshot 2023-12-03 104746.jpg" alt=""><figcaption></figcaption></figure>

Set the correct hostname and time zone.&#x20;

<figure><img src="../../../.gitbook/assets/Screenshot 2023-12-03 105028.jpg" alt=""><figcaption></figcaption></figure>

## Management Port

We need to configure at least one interface for management. I use the following commands at the CLI. Note that an interface has an IP addressing mode, DHCP or static. Make sure to set mode to static if you are trying to assign an IP address.

```
config system interface
 edit port10
  set ip 192.168.10.21 255.255.255.0
  set allowaccess http ssh ping
  set alias "Management"
  set role LAN
end
```

I should only be using HTTPS on a production system, I'm using HTTP for convenience here.

## Exercise

Take a backup of your current configuration. Manually do a diff in NotePad++ and identify the changes that you have made. Document these.
