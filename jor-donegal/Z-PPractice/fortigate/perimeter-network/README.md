# Perimeter Network

One of the most common places to locate a firewall is at the perimeter of a network, seperating the LAN from the Internet.

In this section, I am going to build a typical SME network in GNS3, using a Fortigate.

Create a new project called Perimeter.

After login, you are presented with the main screen. The UI is very intuitive, play around with the windows until you are familiar with the functionality. The CLI access icon is important to us, we will use this for some configuration.

<figure><img src="../../../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

Look through the Security Fabric options. For most equipment vendors, a fabric is a group of devices which act together as one, with multiple interconnects. Fortinet have multiple appliances which integrate, their definition of a fabric is an integrated system with these components. Look at **Security Fabric->Settings**

Look through FortiView and understand what each window is providing. On a production firewall, these displays are full of rich dynamic detail and it is possible to drill down very easily.
