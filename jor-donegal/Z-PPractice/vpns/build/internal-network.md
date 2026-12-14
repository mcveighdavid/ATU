# Internal Network

Now set up the second interface on both firewalls using the GUI.

Enable DHCP at the Firewall.

My diagram shows the settings for FW11. Check what you did in the console by using the command show system interface.

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

On FW10

```
config system interface
 edit port2
  set ip 192.168.1.1 255.255.255.0
  set allowaccess ping
  set alias “Inside”
  set role lan
end
```

On FW11

```
config system interface
 edit port2
  set ip 192.168.2.1 255.255.255.0
  set allowaccess ping
  set alias “Inside”
  set role lan
end
```
