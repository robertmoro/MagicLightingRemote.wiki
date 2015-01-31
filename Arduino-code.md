The Arduino code uses the [Arduino-IRremote](https://github.com/shirriff/Arduino-IRremote) library to translate the bytes into IR-signals. To program you Arduino Nano, download and install the [Arduino IDE](http://arduino.cc/en/Main/Software). Follow the instructions on the [Arduino-IRremote](https://github.com/shirriff/Arduino-IRremote) page to install the library. Get the Arduino files for this project from the repository. Build and upload the software to the Arduino.  

When you receive the following error during code compilation:   

    In file included from Arduino.ino:17:
    MagicRemoteIrCommunication.h:12: error: 'IRsend' does not name a type

You must remove the folder `RobotIRremote` from `C:\Program Files\Arduino\libraries\` or `C:\Program Files (x86)\Arduino\libraries\`.  

Instead of following the steps above, you can also directly upload the precompiled HEX file to the Arduino (ATmega328). Use a command line tool like [AvrDude](http://www.nongnu.org/avrdude/), or GUI tool like [XLoader](http://xloader.russemotto.com/) or [Arduino Builder](http://sourceforge.net/projects/arduinodev/).