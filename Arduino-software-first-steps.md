### Here’s how to get everything up and running so you can upload code to your Teensy:

1. Download and install the[ Arduino IDE](https://www.arduino.cc/en/Main/Software) (not the web editor) and[ teensyduino](https://www.pjrc.com/teensy/td_download.html). 
Don’t use the win 10 app store version, just download the installer.  
For OSX use "[OS software](https://www.pjrc.com/teensy/td_153/Teensyduino_MacOS_Catalina.zip)" and allow it to access your documents folder as described [here](https://www.pjrc.com/teensy/td_download.html#mac_documents_folder).  
1. Install the Arduino IDE first, then Teensyduino.
1. Plug the teensy up to your computer with a micro USB cable. The device has a tiny red led next to the USB jack that blinks when being programmed. After you computer has uploded the code, an orage LED will blink next to the white button on the Teensy. Your computer might also install some things which is fine.  
1. In Arduino go to the tools menu. Under Board select “Teensy 4.1” Under port select whichever one says “Teensy 4.1” under “Teensy ports”. The port number on yours will be different and will change based on the USB port you're using. It will show also up differently on different systems.   
  
1. In the Arduino program open File > Examples > 01.Basics > Blink   
1. In the new widow that opened for "Blink" Go to sketch > Upload. The Arduino IDE will do some work then the Teensyduino window will pop up. It should automatically upload the code. If Arduino or the Teensyduino window says this didn’t happen, press the small white button on the Teensy.   
Once uploaded it will blink differently than it did before. 
  
![Teensyduino window](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensyduino%20window.jpg?raw=true)   
The Teensyduino window   
  
7. Scroll down in the "Blink" code until you see this at t he bottom  
`  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)`  
  `delay(1000);               // wait for a second`  
  `digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW`  
  `delay(1000);  `     
Delay(1000) means wait 1000 milliseconds, 1 seconds. Change these numbers to whatever you want and upload again to see how the LED blinks differently.   
  
Now you’re ready to learn how to use all this to make your own weird music/noise/art/??? Device!   
