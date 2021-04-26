![](https://raw.githubusercontent.com/BleepLabs/dadageek-April-21/main/extras/bbv2_top.jpg)  
The Bleep Base V2   
   
Based on the Teensy 4.1.  
SGTL5000 audio i/o for easy compatibility with Teensy audio library.   
Line out and headphone out with indecently adjustable levels.   
Line in and microphone in.   
9V DC in. 2.1mm center negative connector. 250mA or greater.  
MIDI i/o connected to pins 0 and 1, Serial 1.
2x ws2812 addressable LEDs connected to pin 29 with output for more using the ws2812 serial library.  
8x potentiometers connected to A10 - A17   
8x Tactile buttons connected to pins 30-37  
Photocell on A8  
  
The green light at the top comes on when the device is receiving power. There is no switch to turn anything off.  
`AnalogRead(A10)` would read the top left pot and return 0-1023.   
`digitalRead(30)` would read the left most button but you need to have `pinMode(30,INPUT_PULLUP)` in the setup.   

[Audio library basic example](https://github.com/BleepLabs/dadageek-April-21/blob/main/Basic_Bleep_Base_examples/Bleep_Base_-_Audio_library_basics/Bleep_Base_-_Audio_library_basics.ino)  
[Addressable and regular LED example](https://github.com/BleepLabs/dadageek-April-21/blob/main/Basic_Bleep_Base_examples/Bleep_Base_-_Using_addressable_and_basic_LEDs/Bleep_Base_-_Using_addressable_and_basic_LEDs.ino)  
[USB and DIN MIDI example](https://github.com/BleepLabs/dadageek-April-21/blob/main/Basic_Bleep_Base_examples/Bleep_base_-_MIDI/Bleep_base_-_MIDI.ino)  
Many more to come!  


Schematics and PCB files are [here](https://github.com/BleepLabs/Bleep-Base-v2).  