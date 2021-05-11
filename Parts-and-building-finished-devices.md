[Adafruit](https://www.adafruit.com/) and [Sparkfun](https://www.sparkfun.com/) are both great stores that have a lot of things you might need.  
[Mouser](https://www.mouser.com/) and [Digikey](https://www.digikey.com/) are the major worldwide component warehouseses and has kind of everything but it can be hard to find.  
  
𝕋𝕙𝕖 𝔹𝕒𝕕 𝕊𝕚𝕥𝕖 might have this stuff too but I try to avoid it as best I can, especially when adafruit has done so much for the Arduino community.  
  
***
Soldering your device together and putting it in an enclosure is a great way to keep it operating consistently.   
Here are a few parts and tips to get you going.    
   
[**Permaproto PCBs**](https://www.adafruit.com/product/1606)   
Arranged just like a breadboard, these protoboards make soldering everything together much easier. You can also get a [similar one](https://www.mouser.com/ProductDetail/BusBoard-Prototype-Systems/BR1/?qs=%2Fha2pyFadugkHW63VX3VlZ93%2F4BUgkum3IhpOmlWw0U%3D) from mouser.  
  
**Headers**  
Use [these](https://www.amazon.com/ZYAMY-2-54mm-Female-Straight-Connector/dp/B0778F2MLW/ref=sr_1_3?dchild=1&keywords=1x40+2.54+header+female&qid=1604083552&sr=8-3) (unfortunately I can only find the right size on the bad site) to mount your teensy to the protoboards so you don't risk damaging it and to allow swapping it out for other teensys.  Just chop them down to size.   
If you're using standard DIP chips on your build you can use [these](https://www.adafruit.com/product/2203) kinds of sockets.  
  
**Panel mount**   
[Pots](https://www.adafruit.com/product/562), [switches](https://www.adafruit.com/product/3221), and [buttons](https://www.adafruit.com/?q=buton+panel&sort=BestMatch).  Solder wires to them and connect them to the protoboard then you can easily mount them on an enclosure.  
There are [USB panel mounts](https://www.adafruit.com/product/937) and [DC barrel connectors](https://www.adafruit.com/product/610) but usually just drilling a large hole in  the enclose so you can access the teensy's USB is the best option.   
  
**Enclosures**  
[This](https://www.polycase.com/) site also has a lot of good encloses.  Plastic ones are great as you can cut holes with a standard drill bit. Aluminum enclosures are readily available for guitar effects but you really need a stepped drill (see below) and some cutting lubricant (wd-40 is fine) to make holes safely and precisely. 
[This enclosure](https://www.polycase.com/dc-58p) is large enough for lots of controls and two permaproto boards. But of course finding some old box or making your own weird case is part of the fun!  
  
**Stepped drill bit**  
[Fancy](https://www.lowes.com/pd/Southwire-3-8-in-High-Speed-Steel-11-Step-Drill-Bit/1000056661), [works totally fine](https://www.harborfreight.com/power-tools/drill-driver-bits/step-drill-bits/3-piece-titanium-nitride-coated-high-speed-steel-step-drills-91616.html). These bits work great for metal or plastic and easily cut any size hole you might need.  Since pots, and switches, and jacks, etc. are all a little different these are perfect.    
    
**Power**  
USB power is the default option for the Teensy and is the safest method but it’s not to hard to use other batteries. A simple USB wall charger works but it might introduce noise into your audio output.  
A portable USB power source works well but they have a tendency to turn off if the device being “charged” is not using enough current.   
  
The Teeny has a “Vin” voltage input pin in the top left corner. If USB power is being used 5V is seen here as that’s what’s supplied over USB. This is then regulated down to 3.3V for the Teensy.   
USB and external power can be connected at the same time but it is not recommended.   
The best option is to use 4xAA batteries and a holder like [this](https://www.mouser.com/ProductDetail/Eagle-Plastic-Devices/12BH348-GR?qs=sGAEpiMZZMvxqoKe%252BDjhrtpXfzrf79rJY%2F95fid81jk%3D).   
Non rechargeable AA output 1.5 V so you’re right at the 6V input limit which is fine.   
Rechargeable AAs are 1.25 V and work just fine.   
The Teensy might use 25-100mA so with a 2200mA hour AA you’d get a full day or two's worth of juice  
  
  
To use a 9V or higher supply you’ll need a voltage regulator.   
The 7805 is a classic and just needs a couple caps to work but can get very hot if you use anything higher than 9Vs for the input. A multimeter is recommended at you can test the polarity of the input and the output voltage from the right pin of the 7805 before attaching it to Vin.  
  
Parts:  
[LM7805](https://www.mouser.com/ProductDetail/Texas-Instruments/LM7805CT-NOPB?qs=OYMYEaN9QmBS2GvaX6GSkQ%3D%3D) or similar 5V output regulator. 78l05, LM1117-5, LM1117T-5.0, MCP1700-5 all work.  
[.47uF capacitors](https://www.mouser.com/ProductDetail/Wurth-Elektronik/860010672004?qs=0KOYDY2FL29yCySGI290SA%3D%3D). Really anything from .22u to 1u will work on the input side and .22 to anything on the output.  
Other large capacitors for attaching between 0 and 3.3V. 10uF on up is fine. Here's a [220uf](https://www.mouser.com/ProductDetail/Lelon/REA221M1CBK-0811P?qs=4ZuRpliPd6ypm10Rx2NxPA%3D%3D)  
[DC barrel connector](https://www.mouser.com/ProductDetail/Switchcraft/PC722A?qs=MW%252B0w7tSdpnJ65YeXKyakg%3D%3D) if using a guitar pedal type supply.
[1n4001](https://www.mouser.com/ProductDetail/Diodes-Incorporated/1N4001-T?qs=e%2FRqmsgwm9i%2FVrrtazegeg%3D%3D) diode or similar. Not necessary but if you have the input polarity of a power supply backwards you’ll blow everything.   
  
There are lots of other options and you can directly make 3.3V and connect that to the 3.3V pin of the Teensy but this method is generally more reliable.  
  
![](https://raw.githubusercontent.com/BleepLabs/Dadageek-August20/master/images/voltage%20regulator.jpg)


