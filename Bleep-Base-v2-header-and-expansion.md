The Bleep Base that went along with this session has lots of room for expandability.   
  
![](https://raw.githubusercontent.com/BleepLabs/dadageek-April-21/main/extras/bbv2-header.jpg)  
The sockets on the sides of the Teensy 4.1 allow you to connects jumper wires like [these](https://www.adafruit.com/product/758) to external components or breadboards.  
  
![](https://raw.githubusercontent.com/BleepLabs/dadageek-April-21/main/extras/teensy41pinout.png)   

**DO NOT** connect 5V to any other socket. Anything over 3.3V will damaged the Teensy.     
You can use a 9V center positive power supply like [https://www.mouser.com/ProductDetail/Triad-Magnetics/WSU090-0800?qs=B4sXYbYweUp4FxPlMrmMJw%3D%3D](this) or [https://www.amazon.com/Adapter-Arduino-Schwinn-Elliptical-Recumbent/dp/B06Y1LF8T5/](this) to power the Bleep base. Not a Boss style, stomp box power supply though. Those are center negative.  
   
Pins that start with `A` can do `analogRead()`.   
You can so SPI, i2c, and UART communication with some other pins using [this guide](https://github.com/BleepLabs/dadageek-April-21/wiki/SPI,-i2c,-and-other-serial-communication-methods) and the pinout above.     
The Pins with dots by them are in use and should be left alone.    
The pins on the Teensy 4.1 itself can be used to add ethernet or USB hosting. Info [here](https://www.pjrc.com/store/teensy41.html).   
The line out and line in have pins that can be used for [DC coupled signals](https://github.com/BleepLabs/dadageek-April-21/wiki/Line-level-vs-modular-signals-and-DC-coupling).  
The microphone header is pre-biases so it will work with pretty much any type of mic, piezo, or small speaker.  
  
Full schematics and PCBs files are [here](https://github.com/BleepLabs/Bleep-Base-v2)  
