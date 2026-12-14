# IPSEC Tunnels

Next, we need to build an IPSEC tunnel to join both LANs together. Make sure you have backed up both firewalls before beginning.

On both FW10 and FW11 we will use the GUI for this.&#x20;

On FW10, go to **VPN->IPSEC Tunnels** and select **Create New**.

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

Give the tunnel a name and then press **next**

<figure><img src="../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

Set the address of the remote end of the VPN tunnel, my address is based on my home network, yours will be different.

Set a password and then press next.

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

Set the local interface where you will allow the VPN tunnel to egress from. Also set the remote subnet where the tunnel will egress to.

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

Press **Create**. You are done on FW10.

Set up FW11 in a similar way. Remember to look at a diagram, which subnet is local, which is remote will be reversed!
