# GNS3 on Hyper-V

You should have already completed the Simple GNS3 install and we normally use VMWare Workstation. Review this section <mark style="color:red;">**IF**</mark> you must use Hyper-V.&#x20;

You can use Hyper-V in Azure labs, or on a home computer.

If you search for Hyper-V you will be prompted to **Turn Windows features on or off**. On an old version of Windows, this may be in the control panel. Turn on the Hyper-V features and click **OK**.

You must now restart.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F4ZSLJCotWdQIrIJV7Abw%252Fimage.png%3Falt%3Dmedia%26token%3D210e9e84-3c27-4ace-8368-3cca881fe87e&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ac99f698&#x26;sv=2" alt=""><figcaption></figcaption></figure>

After restart, I log back in again. The Hyper-V manager app should be available and I run it.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FgNW046HKkn0VtF06FXb4%252Fimage.png%3Falt%3Dmedia%26token%3D3d38c844-26bd-414b-aef5-9822ada3d2f3&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=a4a40baf&#x26;sv=2" alt=""><figcaption></figcaption></figure>

On the GNS3 Downloads page, I click to download the GNS3 VM.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FiC9fA6TNizjKghsyRgZC%252Fimage.png%3Falt%3Dmedia%26token%3D74030c95-36c1-4924-b7c2-57271b300e11&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b2ec7d21&#x26;sv=2" alt=""><figcaption></figcaption></figure>

I am given several options, I select Hyper-V. At time of writing, this was over 1GB, you need decent broadband.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FLYFjFGEd5iUnvLzmphJx%252Fimage.png%3Falt%3Dmedia%26token%3D7f8f4072-6f6a-4844-b746-a6f03289a465&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=79fc671b&#x26;sv=2" alt=""><figcaption></figcaption></figure>

The download is in a ZIP format, you need to extract the files, I do so in the Downloads folder.

There is a PowerShell script **create-vm.ps1** which I now run. Make sure there are no errors.

I start the new VM.

Next I open GNS3 and go to **Edit->Preferendes->GNS3 VM**.

I select **Enable the GNS3 VM** and under virtualization engine, I select **Hyper-V** and click **OK**.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252F7D8TjAx3zBhpReqv3TUx%252Fimage.png%3Falt%3Dmedia%26token%3Dffc2f1c6-1936-4668-ab40-6bab5dade418&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=d22e5fbc&#x26;sv=2" alt=""><figcaption></figcaption></figure>

After a few seconds, I can see the additional server.

<figure><img src="https://johnoraw.gitbook.io/lnp/~gitbook/image?url=https%3A%2F%2F3973593522-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FbuXMcoW2S0X8KE0jLpdN%252Fuploads%252FU1b3AfOhQCFKnZT3Lj6F%252Fimage.png%3Falt%3Dmedia%26token%3Dd0f040a7-9770-46a9-bea3-56ccf770323b&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f717687&#x26;sv=2" alt=""><figcaption></figcaption></figure>
