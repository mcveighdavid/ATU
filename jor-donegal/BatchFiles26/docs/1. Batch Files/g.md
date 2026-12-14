# Demo 7

To make our scripts more powerful, we can use the if/else constructs which most programming languages have. The format is the familiar __if__ _condition command_

We can also use negation in __if__ _not condition command_

````dos
:: Batch file to demonstrate conditional branching 
:: By: JOR
:: Initial file: 03JAN18
:: Filename: Demo7.bat

@echo off
cls
title JOR’s Find a File
echo *******************************************
echo This batch file will do stuff
echo This is for demonstration purposes only.
echo *******************************************

SET ospath=C:\Windows\
SET filename=explorer.exe

If exist %ospath%%filename% echo %filename% exists 
````

<figure>
<img src = "https://jor-donegal.github.io/BatchFiles26/images/fig7.jpg">
<figcaption>Fig 7. demo 7 output.</figcaption>
</figure>

Whenever we use if we normally have an alternative else. These can be coded with braces for readability. We can also have multiple lines of commands for both alternatives.

````dos
If exist %ospath%%filename% (
	echo %filename% exists
) else (
	echo No file named %filename%
)
````