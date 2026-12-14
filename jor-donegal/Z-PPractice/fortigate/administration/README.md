# Administration

You can administer the firewall via the CLI or a GUI. Although we may configure via the GUI, we always document the CLI commands, so the configuration is repeatable. In a modern environment, we like to be able to automate configuration.&#x20;

At time of writing, support for NETCONF and YANG is poor, I automate Fortigate configuration using scripts. There is also a REST API.

It is easier to use reporting etc. with the GUI, make sure you can use both!

## Commands

The command syntax is simple and like most other common devices. The command get will retrieve status and the command show will give you system settings. The command set allows you to configure system settings. The command execute runs programs and functions.

## Time Services

After first start up, I configured the time correct zone. I need Internet access for this to work. Alternatively, if I have a time server on site, I can synchronise my time there. On a small site, I may use the Fortigate as the primary source for NTP for the entire site. Where greater precision is required, I may use PtP, however I do not discuss that in my notes.
