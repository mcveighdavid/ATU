# Servers and Services

Any network requires basic infrastructure services. DNS, DHCP, and time services are absolute minimums for correct network operation. In this session, we will look at providing those services securely from the firewall device. This is a completely normal configuration in an SME, or in a branch office. In enterprise size applications, we would not provide the services in this way. We will be much more likely to centralise our services with AAA, probably from active directory.

In this example, I am going to set up a LAN dedicated for security cameras. I am performing this work on a production firewall so some of my port names and settings might be a bit different from your..
