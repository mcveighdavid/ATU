# Build

Create a new project called **FirewallVPN**

1. Create two Fortigate VMs.
2. Create a topology as shown.
3. Connect the first interface in each FortiGate to the WAN switch.
4. **If you are working in a public cloud service like Azure Labs, you must use the NAT element, not the Cloud element!**

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

Port1 defaults to DHCP, you should pick up an IP address.

Login to the console of the Fortigate, using admin and a blank password. It will require you to set a password,

Type the command **show system interface ?** to verify if you have a DHCP address.

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

Type the command **show system interface port1** to see what the configuration is. Note it also allows remote access by default.

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

On FW10 I used the following

```
config system interface
 edit port1
  set mode dhcp
  set alias Outside
  set allowaccess http https ping ssh
  set role wan
end

config system global
 set hostname FW10
end
```

On FW11 I used the following

```
config system interface
 edit port1
  set mode dhcp
  set alias Outside
  set allowaccess http https ping ssh
  set role wan
end

config system global
 set hostname FW11
end
```

## Exercise

To verify, go to a web browser on your host and try to log in to both firewalls. If you have followed the steps correctly, you should be able to login.

Using the GUI, do a backup of the current configuration with some meaningful comment.
