# Configure the Switch

I created an IOSvL2 switch, connected the AAA container and did a ping test as per a previous exercise.

```
# Switch 10

en
conf t
host Switch10
aaa new-model
int vlan 1
 ip address 192.168.0.10 255.255.255.0
 no shut
no ip domain-lookup
exit
```

I create an IOSvL2 switch and connect the AAA container.

I do a ping test as per previous exercises.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F1775798090-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F7jZjCCeeOeHPata2pFLu%252Fuploads%252F0jzLj11e2Od5SfDYR2wK%252Fimage.png%3Falt%3Dmedia%26token%3D46b070ec-1992-4ad3-84ac-5875d568f686&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=8558b303&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Now I need to configure the switch for AAA.

I will create a local account as a way in if the AAA server is down. I am adding no security so you can follow what I did. Use your own initials instead of JOR!!

```
# Switch 10

en
conf t
aaa new-model
username JOR password Passw0rd
username JOR privilege 15
enable password cisco
aaa authentication login default local
end
```

If I log out now and log back in again, I needed to use the username **JOR** and the password **Passw0rd**, and then use the password **cisco** to enable privilege mode.

Test it.

Next, I configure a AAA group called **CP90x**

```
# Switch 10

conf t
aaa group server tacacs+ CP90x
server name AAA1
end
```

This will generate an error because we have not yet defined AAA1.

```
# Switch 10

conf t
tacacs server AAA1
address ipv4 192.168.0.2
key gns3
end
```

I have a group called **CP90x**, associated with a server **AAA1**, which has an IP address of **192.168.0.2**.

I configure telnet for testing.

```
# Switch 10

conf t
line vty 0 4
 transport input all
end
```

I can set up login using both AAA and local as a backup.

```
# Switch 10

conf t
aaa authentication login default group CP90x local
end
```
