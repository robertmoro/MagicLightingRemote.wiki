# Windows console application
The Windows console application is used to emulate all buttons of the Magic Lighting remote control.

Example to change the color of the light to red:  
`c:\>MagicLightingRemoteConsole red`  
if you don't want any feedback, use '/q':  
`c:\>MagicLightingRemoteConsole red /q`  

Type the name of the application to on the console to see all possible arguments.

## Technical details
The console application is written in C#. The solution consists of three projects:
* MagicLightingRemoteCore
* MagicLightingRemoteConsole
* MagicLightingRemoteCoreUnitTests

**MagicLightingRemoteCore**  
The Core of the application 