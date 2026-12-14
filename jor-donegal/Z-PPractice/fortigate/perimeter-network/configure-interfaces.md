# Configure Interfaces

On the Interfaces display, we need to change some settings.

Configure Port1 as before so you can manage the firewall from your host.

* Right-click and Edit
* Give it an alias of Outside
* Change its role to WAN
* Review the other possible settings
* Click OK

Edit Port2

* Give it an alias of DMZ
* Change its role to DMZ
* Give it an IP address of 192.168.2.21/24
* Enable PING on this interface
* &#x20;Click OK

Edit Port3

* Give it an alias of Inside
* Change its role to LAN
* Give it an IP address of 192.168.3.21/24
* Enable PING on this interface
* Enable DHCP Server and set the range to 192.168.3.130-150
* Enable device detection
* Click OK

Edit Port10

* Give it an alias of Management

<figure><img src="../../../.gitbook/assets/image (22).png" alt=""><figcaption></figcaption></figure>

A logical diagram of the network would be something like this.

<figure><img src="../../../.gitbook/assets/image (23).png" alt=""><figcaption></figcaption></figure>
