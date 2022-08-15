The main destiny of Malinka is to be a radio transmitter. You can write the application in any language you want: C, C++, Python, or even Java. You can also use any GUI library. But to keep things simple, my recommendations are:
* [RF24](https://github.com/nRF24/RF24) library, because it works on both RPi and microcontrollers flawlessly
* [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) GUI library, as it looks good and is pretty lightweight  

If you don't want to utilize the X Server, you can even use [LVGL](https://lvgl.io). Anything goes.
# Creating the application
You must install the libraries of your choice. The radio is connected as device 0 on spi 1, and CE is connected to BCM pin 4. So, if you use the RF24 library, the object would look like `RF24 radio(4, 10);`. Interrupt pin is normally disconnected, but with a bit of tinkering it's possible to replace a joystick button with the interrupt pin. Once you have your main executable, you need to make a custom script to run it.
Create a new `.sh` file in `/home/pi/RetroPie/roms/apps` directory. You want to run all dependencies your application needs, and your application at the end. An example bash script can look like:
```
echo "My custom application!"

# run an X server in a screen instance
sudo screen -dmS X Xorg -config /etc/X11/X.conf -nocursor :3
export DISPLAY=:3

# run the application
sudo /home/pi/path/to/my/app &
```

You should see the custom script once uploaded!

 