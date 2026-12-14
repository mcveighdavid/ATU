---
description: High Availability
---

# HA

HA is a function which detects that a physical host or VM has failed and then restarts the VM on another host in the cluster using live migration. Whatever was in memory of the original VM is lost and there is downtime; at least however long it takes to restart the VM; downtime equals reboot time.&#x20;

HA requires shared storage and needs to identify which server to restart the VM on.&#x20;

HA can monitor hosts. If a host fails, HA can take action on its VMs immediately.&#x20;

I use HA when I have VMs that are stateless. For example, if I have a web server or a DNS, queries are made to these servers and if there is no response, the client just makes another query. Database servers or Active Directory are stateful, when you make a transaction, it must be recorded and there needs to be some check that the transaction completed. You may need to check that HA mode does not leave your system in an inconsistent state.

As I start, the VM 100 is on pve33.

<figure><img src="../../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

To set up HA, first create a HA group, include all servers in the cluster and click **Create**. I called this group **WebServers**.

<figure><img src="../../.gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

The _restricted_ option lets me set which servers the VM can move to. If I select on pve31 and 32 and they are both offline, the VM may be moved to pve33. I I select server pve31 and 32 and click restricted, the VM cannot be moved to pve33. We can play with these settings to set a preferred host server for any VM, while still having failover.

The _no failback_ setting prevents the VM from remigrating back to a server which has failed.&#x20;

Next, we add a resource (our VM), and say how many time the VM can be relocated or restarted and add it to the WebServers group.

<figure><img src="../../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

To test, I shut down pve33 from outside, simulating a total failure. It takes a few minutes to relocate (!) but it finally does, on pve31, and powers up again.

<figure><img src="../../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>
