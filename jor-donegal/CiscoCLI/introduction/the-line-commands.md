# The Line Commands

Most network equipment has some sort of **line** command, where line refers to an asynchronous communications line (many years ago, a phone line or serial line) used to connect to a terminal. Each type of line refers to a physical or virtual terminal. Try the command **show line** to see what lines are configured on your device.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FYqrLeHjk2ghUYHQz4ord%252Fimage.png%3Falt%3Dmedia%26token%3D8c19a950-94b3-4e7d-bc5d-1409404af420&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=d43e47a5&#x26;sv=2" alt=""><figcaption></figcaption></figure>

If you do a **show run**, you can see the generic configuration.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FCsjrO8kPpUmtrpIEKhJa%252Fimage.png%3Falt%3Dmedia%26token%3D6a7aa7e0-1a83-442e-89b4-1860bbccbf2d&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=be59350f&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The console port is used to configure a brand-new router when it is taken out of the box. On Cisco equipment, this requires a non-standard cable (DB9 to RJ45), always bright blue in colour. There is only a single console line, line 0. This port must be secured to prevent someone with physical access from accessing the equipment.

Configure console access as shown. Look up and understand all the commands I have used.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3809111052-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FxRpMyC8oFVYcAd6lVljo%252Fuploads%252FulF1eNd99zNUV8KTRciT%252Fimage.png%3Falt%3Dmedia%26token%3D88f0d93b-271b-4b21-b9b5-1f497b441fda&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f6b0a8ea&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Notice the shortcut? I use **conf t** instead of **configure terminal**. From now on, you will be asked for the password each time you login! 

For ease, I will provide all the commands.

Copy

```
line con 0
 password MyConsole
 logging synchronous
 login 
 history size 10
 exec-timeout 6 50
exit
```

On a live system, console messages may show up while you are typing commands. This is a distraction and may lead to you entering incorrect commands. When you set the option logging synchronous, console messages only appear after you press **return**.

Some equipment may have _TTY lines_ (teletype), you will also come across these in Linux. These are intended for serial devices such as printers, modems, dumb terminals etc. VTY ports are virtual TTY ports which are used to telnet or SSH into a device over the network.

Configure VTY as shown. Depending on the device, we may have five or sixteen VTY lines. The example below sets from VTY line 0-15.

Copy

```
line vty 0 15
 exec-timeout 5 30
 password MyTelnet
 logging synchronous
 login
 history size 10
exit
```

An auxiliary port is like a second or backup console port. We will set a simple example for AUX. Devices may not have an AUX port, check before configuring.

Copy

```
line aux 0
 password MyAux
end
```

Do a **show run** to validate your work. What do you notice about the passwords you have typed in? Are they secure? Is this good?

We could create a password preventing a user from entering exec mode by typing **enable password MySecret** but this will also be in plain text, not secure. 
