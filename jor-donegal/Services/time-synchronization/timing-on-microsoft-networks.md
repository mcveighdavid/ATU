# Timing on Microsoft Networks

Microsoft domains need to do things a bit differently. When Active Directory (AD) was first introduced, it had a single central server, a Primary Domain Controller (PDC). There may have been several Backup Domain Controllers (BDCs). Unique services ran on the PDC and as AD evolved, Microsoft removed the distinction between PDCs and BDCs, however the unique services didn’t go away!&#x20;

Do some background reading on Flexible Single Master Operations (FSMO) roles, there are seven with different scopes at time of writing, or five unique roles per domain. Whichever Domain Controller (DC) has the PDC Emulator role is responsible for time synchronisation for the entire domain; all domain members automatically sync their times with the PDC Emulator’s time. Domain members use a secure NTP protocol, which uses authentication to ensure the security and authenticity of the time reference. As AD uses the Kerberos authentication protocol, any time discrepancy of more than five minutes will cause a client device to fail to authenticate.&#x20;

On a Microsoft network, we identify the DC with the PDC Emulator role, and we synchronise it to a valid stratum 1 time source. The rest of the domain clients then synchronise with the PDC Emulator.

Microsoft quote “_Under reasonable operating conditions you can maintain a 1ms accuracy with respect to UTC or better for Windows Server 2016 and Windows 10 Anniversary Update domain members_”. \[1]&#x20;

The Windows version of NTP is called W32TIME and uses the Simple Network Time Protocol (SNTP). In normal operation, W32TIME will check for time drift every 45 minutes.
