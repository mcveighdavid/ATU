# Demo 3

It is always best to warn the user before doing something critical, as automating an error makes it very efficient!

````dos
:: Demo batch file to allow user interrupt 
:: By: JOR
:: Initial file: 03JAN18
:: Filename: Demo3.bat

@echo off
cls
title JOR’s pause test
echo "*******************************************"
echo This batch file will do stuff
echo This is for demonstration purposes only.
echo "*******************************************"
echo
echo *** About to do something critical ***
echo *** press [ctrl][c] to exit or any key to continue ***
pause 

````

<figure>
<img src = "https://jor-donegal.github.io/BatchFiles26/images/fig3.jpg">
<figcaption>Fig 3. demo 3 output.</figcaption>
</figure>
