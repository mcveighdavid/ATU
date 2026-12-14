# Test Functionality

We will need a client and server for testing purposes. I am using the Ubuntu Docker Guest and I configure DHCP as shown in a previous walkthrough. When you setup the internet network, you did set up DHCP?

For a server, I am going to use a c7200 router, it’s the most simple way I can create a server for testing.

<figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

To configure SSH on the router

```
hostname Server1
int gi0/1
 ip address 192.168.1.201 255.255.255.0 
 no shut 
 exit

ip domain-name netcp901.ie
crypto key generate rsa general-keys modulus 1024
ip ssh version 2

line vty 0 4 
 transport input ssh
 login local
 exit

username admin password Passw0rd

ip route 0.0.0.0 0.0.0.0 192.168.1.1
```

I should now be able to login from Client1 to Server1

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

Now create Client2 on the inside LAN of FW11.

<figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

Check that you have a valid DHCP address, then do some ping checking to see what connectivity you have.

From my Client1, I can see the external interface of FW11, but no further.

From my Client2, I can see the external interface of FW10, but no further.

Exactly as planned!

Basic configuration and testing is now complete, do a backup of your firewall configurations with meaningful comments.
