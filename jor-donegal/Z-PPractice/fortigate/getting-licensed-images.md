# Getting licensed images

The exercises in these notes are for simple demonstrations in GNS3. Until recently, Fortigate images worked for two weeks out-of-the-box, its a bit more complicated now.

You can run a Fortigate as a VM directly in VMWare Workstation/ESXi, whenever you want to do complex configurations. The sequence is to&#x20;

1. Create a personal account in forticloud.com
2. Click on Support -> VM images and select VMWARE ESXI as the platform
3. Download the 7.4.8 version - the last file -&#x20;
   1. New deployment of FortiGate for VMware FGT\_VM64-v7.4.8.M-build2795-FORTINET.out.ovf.zip (98.6 MB)
4. Extract the file and then open file on VMware workstation - FortiGate-VM64.ovf
5. Do not spin the VM up yet, change the port1 (network adapter 1) to NAT and do not change anything else.
6. Once it is running, access web interface … search for the IPv4 address in CLI with the command

```
#config sys interface
#edit ?
```

7. Connect via the browser on your host computer.
8. Once in and when it the interface shows a license error, select **evaluation** and enter your Forticloud credentials. Then follow the prompt and it should work!

Thanks to HS for researching and testing this.
