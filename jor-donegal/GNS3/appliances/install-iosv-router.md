# Install IOSv Router

In this session we will install a modern virtual router running Cisco IOX-XE. This is a good device to use on a cloud course, it is a virtual router, this is network functions virtualization (NFV). I am going to assume from the previous session that you know how to install an appliance.

Before you begin, obtain the correct firmware images from your lecturer.

Open the previous project (**IOSvL2**) and save it as **IOSv**.

1. Open the all-devices tab and click **+** to install a new template.
2. Select to **Install from the GNS3 server**

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FnmfCttm7p8lawBjvqwtL%252Fimage.png%3Falt%3Dmedia%26token%3D89b43c1e-bdf5-4974-94de-76f245944358&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=6dbbb716&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. Select the IOSv Router

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FGfbMiPWKnznhyDrvhAQR%252Fimage.png%3Falt%3Dmedia%26token%3D21c5125f-89b6-4fcd-8da4-3283c1f2f6e9&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=5cf2d509&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. Install on the Server VM

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FgWN0Po5WGazhPDxHGQR8%252Fimage.png%3Falt%3Dmedia%26token%3Df7ae174a-2778-4a44-8399-d0f0766a7e17&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=87a5e0c6&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. Accept the default QEMU.
2. Because the images were already in my downloads folder, there were detected automatically.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F4tmpvMNjgNjUpskQEPhw%252Fimage.png%3Falt%3Dmedia%26token%3D1c3a3246-d9c8-4c3b-a2c5-e250dc08e64a&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=4e32303&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. I still needed to click on the .img file and manually find them!

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F4ClzZPG3Hha57DXgAyNV%252Fimage.png%3Falt%3Dmedia%26token%3Df821372f-3aaa-4042-ad1e-6614203ed0ff&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ba96c581&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. Finished.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FPn7rvLNhKPMeLr14yXpO%252Fimage.png%3Falt%3Dmedia%26token%3D1826df74-e3e4-4015-9310-ec3937368c0b&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=71fc8956&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. I drag and drop the router into the project and start it.
2. I connect one interface (GigabitEthernet0/0) to an existing switch and configure as shown.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FovTF3cT0gNf9e8nNmYTI%252F4.PNG%3Falt%3Dmedia%26token%3D80bf796c-45a1-4b63-817d-5e2d078291ad&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=41434fd2&#x26;sv=2" alt=""><figcaption></figcaption></figure>

1. I configure the router with the following.

Copy

```
# Router1
en
conf t

hostname router1
int gi0/0
 ip address 192.168.1.254 255.255.255.0
exit
exit
wr mem
```

1. Finally, I test. I should be able to ping each device from every other device.

### Finally <a href="#finally" id="finally"></a>

You must save the configuration of each device as you would in the real world. At the console of each device, type **write memory**, most of us shorten that to **wr mem**

Save your work and exit, you can then shut down GNS3.
