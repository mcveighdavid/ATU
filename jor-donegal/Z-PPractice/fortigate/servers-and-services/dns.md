# DNS

There are a range of attacks which use DNS, poisoning and man in the middle are well known attacks and you should do some background reading relating to them. When you make a regular DNS query, there is absolutely no guarantee that the data you are getting is real and valid. If I can intercept your DNS query, I can point you in a hostile server without you knowing it.

Many of us will use DNS services like Google (8.8.8.8, 8.8.4.4) or quad nine (9.9.9.9) where clean and policed DNS is provided. You can purchase this functionality commercially. Fortinet provide their own secure DNS service and we will typically use that as a secure source of DNS information.

<figure><img src="../../.gitbook/assets/image (14) (1).png" alt=""><figcaption></figcaption></figure>

I can set which DNS server to use on a per interface basis and use DHCP to configure hosts. In **System->Feature Visibility**, make sure DNS Servers is switched on.

You have options to

* Forward to relay requests to another DNS
* Non-recursive only queries Fortigate’s DNS

Recursive uses the Fortigate DNS first, then forwards unresolved queries to the next server as defined in DNS settings.

I can set up my own zone files, giving almost full DNS functionality to the Fortigate.

<figure><img src="../../.gitbook/assets/image (15) (1).png" alt=""><figcaption></figcaption></figure>

As a branch office, I can now define the local resources in the Fortigate and forward all Internet queries to safe DNS online. The version of code I am using only supports a subset of all the possible DNS record types, but it should be enough for almost any branch office.

<figure><img src="../../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>
