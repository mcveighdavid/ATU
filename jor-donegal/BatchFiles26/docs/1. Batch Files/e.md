# Demo 5

Rather than predefining variables, we can let some user pass parameters as they are running the code. These parameters are called _arguments_, and are passed as %1, %2

I have commented out the cls so you can see the program in its entirety.
Note that you can only pass variables for 0-9.

````dos
:: Batch file to demonstrate arguments 
:: By: JOR
:: Initial file: 03JAN18
:: Filename: Demo5.bat

@echo off
:: cls
Title JOR’s argument test
echo *******************************************
echo Welcome %1 %2
echo This batch file will do stuff
echo This is for demonstration purposes only.
echo *******************************************
````

<figure>
<img src = "https://jor-donegal.github.io/BatchFiles26/images/fig5.jpg">
<figcaption>Fig 5. demo 5 output.</figcaption>
</figure>
