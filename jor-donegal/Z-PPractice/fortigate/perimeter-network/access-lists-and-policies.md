# Access lists and policies

To get any further, we need to add a policy, a rule which allows or denies traffic. We can do a very simple rule, allow all traffic from the internal interface to the WAN interface and NAT the traffic.

<figure><img src="../../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

From my test machine, I can now ping the external network.

<figure><img src="../../../.gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

### Final settings under System.

1. Give admin a complex password or use two factor authentication.
2. The admin account should not be used. Each administrator should have a named account.
3. Under Settings
   1. Name the firewall
   2. Change your time zone to something appropriate.
   3. Switch on Setup device as local NTP server.
   4. Listen on interfaces DMZ1 and Inside1
   5. Click Apply
