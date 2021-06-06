SPI and I2C are digital communication techniques used to communicate will all kinds of devices.  
We've been using I2C to setup the audio adapter and SPI to talk to SD cards without even knowing about it. If we want to communicate with other thing, like accelerometers, color sensors, screen, and may other deceives, there are a few things to keep in mind.   
  
### SPI  
Uses a clock, data out, data in, and chip select pin.  
All except the chip select pin can be shared between multiple devices. Only the chip select needs to be unique.  
Most of the time you'll be able to find a library with info about how to communicate a specific device but you can see the most basic ways of using SPI in the two examples in File>examples>spi   
These pins aren't accessible on the Bleep Base V1 unfortunately. 
  
### I2C
Uses just two pins, bidirectional data and clock.
When setting up the audio adapter I2C is used to tell it what volume to be, what input to use etc. This doesn't mean you can use the pins for another I2C device though.  
Unlike SPI, I2C uses addresses. Each device has a unique address that is usually selectable. For example [this accelerometer](https://www.adafruit.com/product/2019) has a pin that changes the address when grounded. You can attach it to the same pins 18 and 19 of the Teensy and the deices will know when to listen. Again you'll probably find a library to do the actual communication with the chip.   
  
On the Bleep Base V1 the SCL and SDA pins are accessible on the header on the right.  

### Serial / UART  
SPI, I2C, USB and pretty much every other modern communication technique is serial. It just means one byte after another as opposed to [parallel](https://learn.sparkfun.com/tutorials/serial-communication/all).  
"Serial" in terms of the teensy or other micro controllers can more accurately be called UART. It is the most basic way of sending and receiving information. This is what MIDI and the serial monitor use. You probably won't come across it that much but it can be useful when you want to [communicate between two Arduino devices](https://arduinojson.org/v6/how-to/do-serial-communication-between-two-boards/).   
  
On the Bleep Base V1 these pins are used by the MIDI i/o    
  
### MIDI  
Used to communicate with all kinds of music gear, it's really just serial but at a specific rate and language.  
If can be send over USB or the DIN connectors on the top right of the Bleep Base.
All the info on using it is [here for DIN](https://www.pjrc.com/teensy/td_libs_MIDI.html) and [here for USB](https://www.pjrc.com/teensy/td_midi.html)  
[Here's an example](https://github.com/BleepLabs/dadageek-April-21/blob/main/Basic_Bleep_Base_examples/Bleep_base_-_MIDI/Bleep_base_-_MIDI.ino) using the Bleep Base v2.  
   
### MUX  
Multiplexors are used to read the pots and buttons on the Bleep Base V1.  
It's a little advanced but you can add more muxes using the available pins on the Bleep Base header headers with [this guide](https://github.com/BleepLabs/Dadageek-August20/wiki/Multiplexers-and-shift-registers).   
  
### I2S
Used for communication with audio codecs. It's what's taking up most of the pins of the Teensy when using the audio adapter.  It's much more complex than the other but luckily it's all been taken care of for us!  
  


