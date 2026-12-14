# Management Protocols

Management protocol access is set per interface. I never allow management access on an external interface and ideally, you should only have an isolated management interface.

<figure><img src="../../.gitbook/assets/image (9) (1).png" alt=""><figcaption></figcaption></figure>

Telnet does exist, but it is not visible on the GUI by default. Ping is enabled for troubleshooting, use it on internal interfaces only.

IPv4 and IPv6 are configured separately, I do not show IPv6 in these notes.

Fortinet has its own protocols; I will not look at them further here.

CAPWAP is _Control and Provisioning of Wireless Access Points_ and is used for wireless AP control, but in Fortinet, it can be used for switches as well.

LLDP access does exist but does not show on this GUI, it is on newer versions only.

To see hidden features, go to **System->Feature Visibility**
