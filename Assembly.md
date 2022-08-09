# Needed tools
![image](https://user-images.githubusercontent.com/36605644/183702449-c6f3fb2d-e3fe-41d1-b9b4-91c1cb5fd377.png)
To assemble the handheld, you will need both tools and soldering skills. It would be really cool if you had a hotair station - but in this tutorial we will show you how to assemble the Malinka just with a soldering iron. Tool checklist:
* cutting pliers
* tweezers
* solder (preferably thin and containing lead (Sn60Pb40), i use 0.4mm)
* desoldering wire 
* kapton tape
* double sided tape
* flux or soldering paste
* IPA alcohol/isopropanol
* a multimeter (a cheapest one will even do)
* a screwdriver
* ESD cloth along with an ESD brush
* third hand and/or PCB holder
* and of course, a soldering iron.
Optional, but really recommended:
* straight pliers
* desoldering pump
* compressed air
* a magnifier

# BOM
![dsds](https://user-images.githubusercontent.com/36605644/183704973-146618c2-46a1-47fd-b507-26c418b1bcdf.png)

The Bill-Of-Materials is included in the repository. You will need two M2.5 screws with nuts and washers too, for the assembly process. Don't remember about the SD card too!

# Assembly
Before assembling process, make sure that you have everything you need - all parts and tools. The assembly process can take up to 6 hours, so prepare a cup of water and haribo bears too, just to keep you motivated during the process. Let's go!
### Soldering the FFC connectors
We will begin with the hardest part - just so if you screw up, you won't waste so much time. Preheat your soldering station to your favourite temperature.
![image](https://user-images.githubusercontent.com/36605644/183706286-337e08de-aa53-4cd8-af7e-0482b7da70cf.png)
Mount your PCB so its rigid and you can solder it in a comfortable way. Apply a generous amount of solder flux on the pins.
![image](https://user-images.githubusercontent.com/36605644/183706627-da7c6fb5-0793-4d53-af47-1d8504cc4172.png)
Stick the connector on place, and align it so the pins are meeting pads almost perfectly. Take your time. If you are sure you did it well, solder one mounting pad on the side of the connector:
![image](https://user-images.githubusercontent.com/36605644/183707008-79015ad1-c477-45a4-ba73-0aafff51260d.png)
Solder the other side too, and again check if nothing moved. If you think everything's fine, then apply solder on all the pins. Basically, you want to make a huge solder bridge like here:
![image](https://user-images.githubusercontent.com/36605644/183707295-8baa8120-eb71-4d1c-ac12-e394190aa6ba.png)
Don't panic if it looks ugly, everything's under control! Take the desoldering wire, and slide it across all the pins. Remember to cut down tinned fragments, and apply more flux if needed.
![image](https://user-images.githubusercontent.com/36605644/183707808-d336baa8-5a89-48eb-a499-0a7bafebc0cd.png)
Once finished, it should look quite neat already. Make sure if there aren't any bridges left, and if so, remove them.
![image](https://user-images.githubusercontent.com/36605644/183707990-679379e3-f019-415d-9355-557aeb496421.png)
After this step, the connector is basically soldered. Now we need to clean the remaining flux - apply a lot of IPA alcohol, and use brush and cloth to remove the remaining flux. It should be removed from the connector, pins, and of course - brush the inside of the connector too. A good approach is to put some alcohol inside, wait a second, and apply some compressed air inside. No flux can remain inside the connector! Remember to flip the lever during cleaning too.
![image](https://user-images.githubusercontent.com/36605644/183708281-df457b97-e6fb-41e8-abe4-7ba2ac1c6dcb.png)
Once finished, the connector should look pretty well, and no flux should be visible. 
![image](https://user-images.githubusercontent.com/36605644/183708721-3eb1828c-b8c8-4fb0-89b8-c773964021e6.png)
![image](https://user-images.githubusercontent.com/36605644/183708737-d713f1f8-480a-4619-8ff1-ae8125ab58b4.png)
Congratulations, if you made it so far! Take a break, eat a haribo bear. There are only 3 smaller connectors left!! Repeat the process for them too, but if you feel confident, try soldering them just by applying only necessary amount of solder. Use magnifier or your phone if you need to see connections more clearly, as I do:
![image](https://user-images.githubusercontent.com/36605644/183709258-7ae6c179-b4a5-430f-8eb1-16398fc769e3.png)
Once we are done with them, the hardest part is over. Time for the semi-hard part - the Raspberry Pi. Don't mind that my Pi is cut in the corner, you **don't** need to do it. Mount the Pi on it's place using two screws, washers are necessary to not damage the PCB!
![image](https://user-images.githubusercontent.com/36605644/183709705-46685978-bb1d-410a-8c32-3064fd495edd.png)
![image](https://user-images.githubusercontent.com/36605644/183709747-08b61a7e-930d-4063-9cac-60bd311f5d45.png)
The Pi is surface-mount here, which means that soldering it will be quite different. You need to put the tip of soldering iron into the "cup", put some solder on it, and remove the iron. Remember to apply the flux if needed. Repeat the process for other 39 cups: 
![image](https://user-images.githubusercontent.com/36605644/183710273-c8f56247-7bc9-4fd5-a4cd-28fe45b20867.png)
Remember to clean it from remaining flux, using IPA, cloth and brush. Once you think you're done - you **must** check if you have soldered all pads correctly. Use some common pins and exposed pads for that, and check along with this list (first 3.3v pin is the square one):
![image](https://user-images.githubusercontent.com/36605644/183711183-3fa64f4e-8b86-4df5-a7d6-10d65c1116e6.png)
```
3.3v,       VBAT
I2C_SDA,    VBAT
I2C_SCL,    GND
RADIO_CE,   BTN_SELECT
GND,        BTN_UP
MCP_CS,     RADIO_CSN
BTN_LT,     GND
BTN_LEFT,   BTN_RIGHT
3.3v,       TFT_DC
TFT_MOSI,   GND
BTN_Y,      TFT_RESET
TFT_SCK,    TFT_CS
GND,        BTN_DOWN
BTN_RT,     BTN_A
BTN_B,      GND
BTN_X,      SOUND_L
SOUND_R,    GND
RADIO_MISO, BTN_START
TFT_LED,    RADIO_MOSI
GND,        RADIO_SCK
```

(todo; need to take some pics!)
Solder the 40 pin connector **first**. Solder two positioning pads (and make sure its positioned very well), then solder all pins together. Remember to put **a lot** of soldering paste. Next, take desoldering wire and get all the solder from the pins, which should leave only as much as needed (thus, soldered). Once the process is done, inspect connections very wisely.
If you think you've soldered it well, put some isopropanol on it and clean all soldering paste with brush - even inside the connector. Once you're finished, clean residual paste with ESD cloth.
Solder other connectors, ICs, then passive elements. At the end, solder the Pi. Its surface mount here, so soldering it will be a bit tricky - first you need to secure it with mounting holes, to keep it in place. Each pad needs to be heated up well, it would be best to put the tip inside. Remember about soldering paste. At the end, check the connections with multimeter - if everything's good, you can attach both joysticks, battery and LCD.