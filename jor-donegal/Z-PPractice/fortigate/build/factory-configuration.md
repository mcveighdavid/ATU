# Factory Configuration

On taking a new firewall out of the box, there is a set configuration. You can reset to this default at any time. Power up the unit and wait for the status light to flash. Then press and hold the reset (using a paper clip or similar) until the status light flashes rapidly. On low-end firewalls, Port1 is set as a management interface and on high-end models, there is a dedicated management interface (MGMT).&#x20;

If you are the console of a working Fortigate which you want to reset, type

```
execute factoryreset
```

and then press "y" to confirm.

Once the status light is on solid, the unit is booted and ready for initial configuration. DHCP is configured on the management interface of low-end models and the default management address is 192.168.1.99/24. If you plug in a laptop with DHCP enabled, you will automatically get an IP address.&#x20;

Best security practice is to configure the device via this management interface which does not connect to a routed network. This eliminates one path of vulnerability to remote attack.

On low end models, all internal ports are configured as part of a single switch.

Most network devices have a direct console port, on a Fortigate this may be a USB port. You can use Putty or any other terminal programme to access the CLI via this port.
