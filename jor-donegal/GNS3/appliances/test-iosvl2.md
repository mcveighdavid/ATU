# Test IOSvL2

Previously, we installed an image, now we will test it.

1. I drag a second instance of the switch into the workspace.
2. I select connections from the toolbar and link the two switches using gi0/0 on each.

![](https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FEvK9fNdWCVj0L1CY8rpA%252Fimage.png%3Falt%3Dmedia%26token%3D9b0991ac-259d-47f0-b68d-2e31f71c2597\&width=768\&dpr=4\&quality=100\&sign=1f877738\&sv=2)

1. Click the label button to see the connection labels and then click the start button to power up the devices.

![](https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FmXm07Wo4t09ElfDv8O8m%252Fimage.png%3Falt%3Dmedia%26token%3D40289e2f-d19e-4c91-9d87-b90a88897b6c\&width=768\&dpr=4\&quality=100\&sign=61792b1d\&sv=2)

1. Click the Console button to access the devices. It is a bit slow to boot up and CPU and Memory go to 100% on the VM while it is doing so.

![](https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FqelNXyCRxykrHuq8pKYf%252F3.PNG%3Falt%3Dmedia%26token%3Dab5f2a47-e401-4f9d-b15b-fb613d1f20de\&width=768\&dpr=4\&quality=100\&sign=d46558ac\&sv=2)

1. Time to do a quick test. I configure the two switches as shown. Do not worry for now if you don’t understand the significance of the commands.

Copy

```
# Switch 1
en
conf t
host Switch1
int vlan 1
 ip address 192.168.1.1 255.255.255.0
no shut
exit
exit
wr mem
```

Copy

```
# Switch 2
en
conf t
host Switch2
int vlan 1
 ip address 192.168.1.2 255.255.255.0
no shut
exit
exit
wr mem
```

1. I can now do a ping test between switches.

![](https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FQtslqwF8gRTUNRt150Uz%252Fimage.png%3Falt%3Dmedia%26token%3D93b7e6d2-4fcb-4ee5-bd9a-5470e30443eb\&width=768\&dpr=4\&quality=100\&sign=397bf400\&sv=2)

The first ping always fails, we will cover why in lectures! And we will not be using VLAN1, but this was fine for a test.

### Finally <a href="#finally" id="finally"></a>

You must save the configuration of each device as you would in the real world. At the console of each device, type **write memory**, most of us shorten that to **wr mem**

Save your work and exit, you can then shut down GNS3.
