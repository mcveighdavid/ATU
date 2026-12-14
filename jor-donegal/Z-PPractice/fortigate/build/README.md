# Build

Instantiate and power up the FortiGate appliance.

Create a Cloud appliance and connect port1 of the FortiGate to the Cloud. A quick reminder, if you are using Hyper-V, you may have to ensure Mac Address Spoofing is allowed!



My GNS3 instance is connected to a network 192.168.5.0/24 with DHCP.

<figure><img src="../../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

Open a console.

The initial username is admin and there is no password.

After you login, you will be required to set a new password. Use **Passw0rd** for this exercise.

Type the command&#x20;

```
show system int ? 
```

and verify your IP address. Mine is 192.168.5.150.&#x20;

<figure><img src="../../.gitbook/assets/image (1) (1).png" alt=""><figcaption></figcaption></figure>

We are working with an old Fortigate version, so a modern browser may refuse HTTPS.&#x20;

Allow HTTP. Type the commands

```
config system interface
edit port1
set allowaccess ping http ssh
end
```

You should now be able to access the firewall from your host computer. Login using **admin** and **Passw0rd**

