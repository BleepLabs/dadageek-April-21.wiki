### Memory types  
The Teensy 4 has two main types of memory flash, aka program space, and RAM.  
There is about 8MB of flash and 524 kB of RAM.  
**Program space** cannot be changed by the code, it is written once when uploading then stays. It is non-volatile meaning that it stays there when the Teensy is unpowered.  
**RAM** is where all the variables are held. It is volatile.  
There's also 4284 bytes of **[EEPROM](https://www.pjrc.com/teensy/td_libs_EEPROM.html)**, a special type of memory in the Teensy that persists after the power is turned off. You can only write to it 100k times or so. This seems like a lot but it's easy to do things very quickly.
  
Lets say we want to sample some audio. Audio is sampled at 44.1kHz by default. Each sample needs 2 bytes. Stereo would then need 4 bytes, 44100 times a second.  If we were to use RAM we could store 1024/44.1/2 = almost 6 seconds of mono audio.  
A lot of the RAM is being used to do all the things you've programmed the Teensy to do, though, so it might only be half of that, and less if you're using a delay or reverb which take a lot. Also, any recording would go away once the power was turned off as it's volatile memory, but it's still a great and fast way to sample. 
  
See [this example](https://github.com/BleepLabs/dadageek-April-21/tree/main/Class_code/Class_7/Samplers_-_v2) on how to sample to flash and RAM.  
  
### WAV2sketch    
If we want to store more than RAM can hold and we don't need to change the samples while the device is running, we can store them in the humungous program space.  
    
The first step is to prepare the file. [Audacity](https://www.audacityteam.org/download/) is free software for simple audio file manipulation. Can converting pretty much any audio to .WAV.   
If you want some samples [this site](https://samples.kb6.de/downloads.php) has pretty much every drum sample ever and [Free Sounds](https://freesound.org/) is full of interesting user submissions.    
    
**WAV2SKETCH**    
This file is located in the audio.h library folder.    
  
OSX: Find the Arduino or Teendyduino app. Right click and select Show Package Contents. Open Contents > Java > hardware > teensy > avr > libraries > Audio > extras > wav2sketch > and open **wav2sketch.html** with your browser.  
   
Windows: If you installed to the default directory, go to `C:\Program Files (x86)\Arduino\hardware\teensy\avr\libraries\Audio\extras` and open `wav2sketch.html` with your browser.   
   
Be sure to bookmark it so you won't have to go through all those directories again.      
  
This program will open a wav file and output an array.  
![](https://raw.githubusercontent.com/BleepLabs/dadageek-Feb21/main/docs/wav2sketch-browser.jpg)  
Output sample rate should be auto  
Encoding should be PWM    
After you choose your file and it will show two link. Click the one ending in .cpp to download it.     
   
Open this file with any text editor. Here I'm using [Sublime](https://www.sublimetext.com/) but anything will do.    
![](https://github.com/BleepLabs/dadageek-Feb21/blob/main/docs/audio_array.jpg?raw=true)    
  
We just want to copy everything after `PROGMEM` into your Arduino sketch but we should do a few things in Arduino first.    
    
**Enable Code Folding** - This allows you collapse things inside curly brackets, such as the massive arrays we just made.   
In the Arduino IDE Go to file > presences and check the box for Enable Code Folding     
     
**samples.h**  - To keep things tidy it's nice to have a separate file for all the samples but it's not necessary.    
Click the down arrow bellow the serial monitor icon on the right top of the Arduino IDE window and make a new file called "samples.h".    
![](https://github.com/BleepLabs/dadageek-Feb21/blob/main/docs/sample_tab.jpg?raw=true)    
    
Copy the sample array here as shown. you an see the first one is folded while the second on isn't.     
You can fold and unfold with the tiny [-] and [+] in the code line numbers circled in red on the left.    
     
You also need to make a new `#define` for the length of each array. We use defines as they don't take up memory and can be used to set sizes of arrays if we want.  Just use the number from the array as shown. (In case you're wondering we can't use `sizeof()` as it doesn't work with pointers)    
   
Now in the main .ino you just need to have `#include "samples.h"` somewhere in the declaration sections.  
   
[This example](https://github.com/BleepLabs/dadageek-April-21/tree/main/Class_code/Class_7/Samplers_-_v2) has a few samples already converted.  
       
### SD card   
Cards can hold gobs of data but are much slower than serial flash chips. 
If you want to play back samples without changing the speed you can use the [https://www.pjrc.com/teensy/gui/?info=AudioPlaySdWav](playSdWav) object.  On the 4.1 you can play at least 4 mono samples back at once if the card is good and not too fragmented.  
       
_What about the "play mem" and play SD examples in the audio library?_   
These work but you can't change the speed, just play them back.    
    
### External Flash  
More memory can be soldered on to the bottom of the 4.1. This gives you lots of space you can update while the device is running but it needs to be erased each time you want to write to it, which can take a few seconds per second of memory.  
  
![](https://raw.githubusercontent.com/BleepLabs/dadageek-April-21/main/extras/teensy41_memory_small.jpg)  
QSPI PSRAM on the left, Flash on the right.  
  
[This code](https://github.com/BleepLabs/dadageek-Feb21/tree/main/Class-7/serial_flash_sampler_bleep_base) is an example of how to sample to flash but is a little confusing as it's for a different version of dadageek hardware. I'll have more info soon once I get a chip for my 4.1
[This](https://www.mouser.com/ProductDetail/Winbond/W25Q128JVSIQ-TR?qs=%2Fha2pyFadug2TUVEhbfM5KgZ8P1%252BvsVof3yBZh8KkRNeKbu4RZ%2FjMQexLBohtVeA) is the chip installed on the base. It can hold 128 Megabits which is 16 Megabytes.    
Flash can be read from very quickly but takes time to write to as you need to erase what's there before writing. Flash cards and SSDs do this but it's automatic. Of course we have to do everything ourselves.   
The samples are stored in banks on the flash chip to make it simple, all of the same calculated size. This is `sfblocks` in the code.  
A bank must be erased before data can be put in it. This takes about 500 millis per block. Once a sample is recorded it's length and starting location are stored in EEPROM.  
On startup, the Teensy checks this memory and remembers the starts and lengths of all the samples.  
There is a slight buzzing sound while you're recording but it shouldn't be in the samples.
  





