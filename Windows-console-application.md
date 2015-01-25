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
Use static method `SendColorCode(MagicColor colorCode, string portName = null)` of class `ArduinoCommunication` to emulate one of the buttons of the remote control and send the command to the light. Use one of the static properties on class `MagicColors` to get a value for the first argument. For example: `MagicColors.Blue`. The optional second argument `portName` is port first used to communicate with the Arduino. The software finds out on which port the Arduino is connected. No configuration is necessary. After successful communication between PC and Arduino the used port is stored in the static property `PortName` of class `ArduinoCommunication`. You can use this value for the time you use the `SendColorCode` method.

Example:   


    using MagicLightingRemoteCore;   

    namespace MagicLightingRemoteConsole    
    {    
        class Program    
        {    
            static void Main(string[] args)    
            {    
                ArduinoCommunication.SendColorCode(MagicColors.Green);    
            }    
        }    
    }
