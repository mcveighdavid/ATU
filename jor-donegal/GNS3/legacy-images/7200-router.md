# 7200 Router

In this demonstration, I am going to create a Cisco 7200 router. This technology is being deprecated as it uses the old MIPS emulation. However, its still worth taking a look at. I updated these notes in September 2024 due to permissions problems.

First, go to the module pages on Blackboard and download the image for the 7200 router. If you are using GNS3 in a VM, you need to use WinSCP or similar to copy the image up to your download folder in Ubuntu.

Open GNS3 and create a new project called **CiscoIOS**

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FdLI6OaUmIiusQ66NVuCv%252Fimage.png%3Falt%3Dmedia%26token%3D336c359e-09b4-4dab-afdc-c0547a5a6976&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=32fdddf6&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Select **Routers** and then **New Template.**

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FeP9dySg6PJ7ppLGxzoJl%252F1.PNG%3Falt%3Dmedia%26token%3Ddc7931c7-abc7-4f33-b2ca-d28c93d69d9f&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=702cf500&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Install from the GNS3 server, click **Next**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FfeY7usynLx3k9zEnLbT1%252Fimage.png%3Falt%3Dmedia%26token%3Dfb88f292-9c92-4e2f-b747-860ff3a4281d&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=38e5e7f6&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Select **Routers** and then **Cisco 7200**. If the option is not there, then click **Update from online registry**. Then click **Install**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FXGZmxtrqsiSfvosjnRtw%252Fimage.png%3Falt%3Dmedia%26token%3De8ad5370-982d-49d2-9f8a-8ec7aba0fc20&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b68506b5&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Install the appliance on the local computer. Click **Next**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F2ll8l6nKUKDp6yTf9Tws%252Fimage.png%3Falt%3Dmedia%26token%3D5d4e5894-b55b-492e-b4d0-85ff649d43b8&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=fb597d9b&#x26;sv=2" alt=""><figcaption></figcaption></figure>

If you get a message that there are no installation instructions available, click **Next**.

Now we get a missing files message, as GNS3 cannot find the exact version with the correct checksum. Click to allow custom files. Select the version shown and click to **Create a new version**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FweEbu2S2zb2iARK1ackH%252F3.PNG%3Falt%3Dmedia%26token%3Dc73e9b05-2aaa-4591-a5a9-bc56dc4f3b41&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f97e09a0&#x26;sv=2" alt=""><figcaption></figcaption></figure>

Give it a unique name then click **OK**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FyLQAaHyy0i1F7sXcbKRn%252Fimage.png%3Falt%3Dmedia%26token%3Dadf30dff-7caa-4bc3-ad85-8be3399f4d0c&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=aae14219&#x26;sv=2" alt=""><figcaption></figcaption></figure>

My filename is the name proposed, but .bin not .image.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FrMiQIXn3MV9Sd1dErOtY%252Fimage.png%3Falt%3Dmedia%26token%3Dc2638588-dbfd-49cc-8b43-073dcbf20e8c&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=8e07a653&#x26;sv=2" alt=""><figcaption></figcaption></figure>

I click OK and it tells me it is ready to install. I select it and click **Next**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FprRQsIoKGdTEol8o0fpB%252Fimage.png%3Falt%3Dmedia%26token%3Dedd2700a-c82d-41a0-966c-8755c9cf1787&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=c591ac39&#x26;sv=2" alt=""><figcaption></figcaption></figure>

After clicking to confirm, I have the router!

I drag it to the project to make sure it works. When you complete this, power it up and see if you can get to the terminal.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FZlHkOhQ6WIxTnJkioDBx%252FCapture.PNG6.PNG%3Falt%3Dmedia%26token%3Dd550bdee-7ce3-4b84-92e3-09bf1ae6b8da&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=853a5553&#x26;sv=2" alt=""><figcaption></figcaption></figure>
