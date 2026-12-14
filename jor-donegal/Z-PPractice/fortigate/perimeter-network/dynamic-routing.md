# Dynamic Routing

The router and firewall need to be able to exchange routes. I will configure this very simply with RIPv2.

```
router rip
 version 2
 redistribute connected
 network 192.168.3.0
 no auto-summary
```

On the firewall, I will configure graphically. I specify

* The network and interface to use RIP on
* V2 only
* Redistribute, Connected and Static

<figure><img src="../../../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

If I look at the routing monitor on the firewall, I should see all the routes I need.

<figure><img src="../../../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure>

If I check the router, I should see the same, including a default route.

<figure><img src="../../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure>

You should be able to understand the routing table above!

Do a ping test now to see how far you can get. You still cannot get beyond the firewall!
