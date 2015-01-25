# Windows console application
The Windows console application is used to emulate all buttons of the Magic Lighting remote control.

Example to change the color of the light to red:  
`c:\>MagicLightingRemoteConsole red`  
if you don't want any feedback, use '/q':  
`c:\>MagicLightingRemoteConsole red /q`  

Type the name of the application to on the console to see all possible colors and arguments.

## Technical details
The console application is written in C#. The solution consists of three projects:
* MagicLightingRemoteCore - The Core of the application. You can use this project/DLL to write your own application.
* MagicLightingRemoteConsole - A small layer that allows you to use the core from the command line.
* MagicLightingRemoteCoreUnitTests - Unit tests to test the core project of the solution. You can also use this code as a reference on how to use the core DLL.

## Core API
....


