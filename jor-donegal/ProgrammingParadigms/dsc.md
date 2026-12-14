---
description: Desired State Configuration
---

# DSC

If we are scripting an appliance, it is normal to login via SSH and run the script as a set of commands. If I wanted to see the status of an interface, I could type **show interface gi1/1** at the command prompt, or I could send the same command in a Python script and parse the response. We called this _screen scraping_. There are certain things we need in configuration tools that screen scraping and the CLI could not provide.

1. Most programming languages are imperative; they are a list of instructions saying what to do. For a configuration tool, we need it to be declarative; we need the language to define the desired state of the server and let the tools figure out what to do. If anything.
2. Configuration management should be idempotent; that is, if you run it multiple times, you get the same result. The tool should set the state of a server but check first to see if an action needs to be taken.
3. To meet the above requirements, the configuration management tools must avoid describing the actions to be taken and instead declare the desired state. Procedural programming requires us to trap all possible errors in the code, we will avoid that.
4. It would be useful if the tools could be OS aware, such that specific providers could apply a state to different operating systems, transparent to the user.
5. We need each node to be independent, so that&#x20;
   1. A security issue on one client does not affect any other.&#x20;
   2. Performance issues or a crash on one client does not affect any other&#x20;

This approach to programming is unique, and ideally suited for configuration management. In Windows, DSC has been built into PowerShell. For heterogeneous systems, tools like Ansible have these properties. 
