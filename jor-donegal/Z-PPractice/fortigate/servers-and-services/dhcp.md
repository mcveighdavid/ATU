# DHCP

Interface three is unused and first I am going to configure a static IP address. Although this will be a DMZ, if I said that option, I will not be able to configure this subnet with DHCP. I will leave the role undefined.

<figure><img src="../../.gitbook/assets/image (11) (1).png" alt=""><figcaption></figcaption></figure>

When I created this interface, I gave it an IP address of 192.168.12.253/24, this is Firewall 253 so I reserve the last octet as 253 on every subnet. I enable DHCP, allocating addresses from 100-199. I clicked OK to create.

If I click on + I can access the advanced options. I can also access these by the CLI.

<figure><img src="../../.gitbook/assets/image (12) (1).png" alt=""><figcaption></figcaption></figure>

I now can define all the standard parameters of DHCP. You should have already covered DHCP, I am not going to go into it in further detail here.

The MAC reservation tab is interesting, it includes access control. I have options to assign, reserve, or block the assignment of IP addresses. I can also set the default for unknown MAC addresses. In this case, I can identify all my security cameras, so once this LAN is configured, I will block the assignment of IP addresses to any unknown host.

<figure><img src="../../.gitbook/assets/image (13) (1).png" alt=""><figcaption></figcaption></figure>

## Doing a Diff

Now do a backup of the configuration noting the time and filename.

When I compare this with the other most recent backup using NotePad++ compare, I can see the differences. Up at the top of the configuration:

```
edit "port3"
        set vdom "root"
        set ip 192.168.12.254 255.255.255.0
        set type physical
        set alias "CCTV"
        set snmp-index 3
```

And down around line 6880:

```
config system dhcp server
    edit 2
        set dns-service default
        set default-gateway 192.168.12.254
        set netmask 255.255.255.0
        set interface "port3"
        config ip-range
            edit 1
                set start-ip 192.168.12.100
                set end-ip 192.168.12.199
            next
        end
    next
```

I now know how to script setting and interface AND configuring DHCP on an interface.
