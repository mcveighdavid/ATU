# Testing

If this were a real system, I would now telnet to Switch10 from a client.

I am going to cheat and telnet from Switch10 to Switch10! The username and password are both gns3, remember!

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F1775798090-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F7jZjCCeeOeHPata2pFLu%252Fuploads%252FFG73H0Lt8uc2BoBFXDOy%252Fimage.png%3Falt%3Dmedia%26token%3D1592b396-9d99-4af9-a468-0612511d9faa&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=da9dd6e8&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The **show line** command indicates the console (CTY) is active.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F1775798090-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F7jZjCCeeOeHPata2pFLu%252Fuploads%252FVq0kHwpdxrOc0k8hQc6c%252Fimage.png%3Falt%3Dmedia%26token%3D5efdbb63-ae3b-48e0-ae48-2ec06bb22e27&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=95302214&#x26;sv=2" alt=""><figcaption></figcaption></figure>

### Finally <a href="#finally" id="finally"></a>

You must save the configuration of each device as you would in the real world. At the console of each device, type **write memory**, most of us shorten that to **wr mem**

On VPCS, use the command **save** before you shut down.

Save your work and exit, you can then shut down GNS3.
