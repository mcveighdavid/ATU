# Live Migration

With our cluster, we have three copies of the VM, so we have met an availability requirement. But the VM only runs on one physical server. If we want to move the running instance to a different server, we need to do a live migration.&#x20;

I set up a ping on the host, to the Ubuntu VM.

```
ping 192.168.171.134 -n 100
```

I right-click the VM and select **Migrate**.

<figure><img src="../../.gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

It is a small VM and moves in seconds, without dropping a single ping.

<figure><img src="../../.gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

If you can afford to shut down the VM, it will be quicker moving. For me, as the VM is on Ceph, moving was almost insantaeous.&#x20;
