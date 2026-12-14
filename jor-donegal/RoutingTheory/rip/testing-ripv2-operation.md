# Testing RIPv2 Operation

After configuration, the routing table on router10 was examined. It has the correct gateway of last resort which was set statically (S\*). It shows a range of connected (C) subnets in addition to its own local (L) interfaces.

<figure><img src="../.gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

The routing table on router11 was then examined. It has the correct gateway of last resort as being via Router10 and it learned it via RIP (R\*). It shows one connected (C) subnet in addition to its own local (L) interface. It shows three separate networks as being learned via RIP (R), all of which are reachable via Router10 (192.168.2.10).

<figure><img src="../.gitbook/assets/image (74).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (75).png" alt=""><figcaption></figcaption></figure>

The routing table on router11 was then examined. It has the correct gateway of last resort as being via Router10 and it learned it via RIP (R\*). It shows one connected (C) subnet in addition to its own local (L) interface. It shows three separate networks as being learned via RIP (R), all of which are reachable via Router10 (192.168.2.10).

<figure><img src="../.gitbook/assets/image (76).png" alt=""><figcaption></figcaption></figure>

Done!
