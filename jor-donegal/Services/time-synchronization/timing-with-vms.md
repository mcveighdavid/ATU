# Timing with VMs

A range of issues may exist with time synchronization in a virtualized environment. One interesting issue I have seen is where the host computer is configured to synchronise time on the VM. This all goes horribly wrong if the DC is a VM and the host is a Hyper-V server in the domain. A type of race condition can result, with the clock working so well it will do an hour in about 30 minutes!&#x20;

In a virtualized environment, we need to be careful that we understand where devices are getting their time reference from!
