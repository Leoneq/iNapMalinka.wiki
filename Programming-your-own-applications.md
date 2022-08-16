The main destiny of Malinka is to be a radio transmitter. You can write the application in any language you want: C, C++, Python, or even Java. You can also use any GUI library. But to keep things simple, my recommendations are:
* [RF24](https://github.com/nRF24/RF24) library, because it works on both RPi and microcontrollers flawlessly
* [LVGL]](https://lvgl.io) instead of Nuklear if you want a 
* [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear) instead of LVGL, if you want a lightweight library

Note that both RF24 and LVGL can be programmed in C and Python! I will show an example of creating a robot arm interface, using NRF24L01 and Arduino. Quoting the famous electrician, *let's get started!*

# What is LVGL
The "Light and Versatile Embedded Graphics Library", so LVGL in short, is a powerful GUI library (and is also opensource!) It can run just on 16kB RAM, and still offers beautiful GUI effects and animations known from "desktop" UI libraries. It can work on pretty *any* platform, and porting is quite easy. There's also drag-and-drop editor for GUIs, and a PC simulator which we will use. 
## Setting up the environment
We will create a GUI application on a PC simulator, and then port it to Raspberry. If you want, you can program directly on Raspberry too, but the compile time can be significantly longer. 

Head to (their wiki page)[https://docs.lvgl.io/master/get-started/platforms/pc-simulator.html] and install the simulator depending on your platform, and IDE. 
!! todo because i need working lcd for that 

# Setting up the test platform
The test platform is going to consist of an Arduino, just because of popularity. Anything else, such as STM32, ESP32 would be fine as well.
The microcontroller will take care of three servos, a relay with an electromagnet as output devices, and a switch and a BMP180 sensor as input devices. 
The remote (Malinka) will send data to the microcontroller every time the input from user changes (such as the servo angle), and the sensor data will be sent to the remote every one second. Essentially, if you want to make a similar platform you will need:
* a microcontroller of choice
* 3x MG90 or SG90 servos
* DS18B20 temperature sensor
* NRF24L01 module
* a tact switch
* 4.7kΩ resistor
* any digital sensor, could be even a tact switch; I use an opto sensor
Follow the schematic to assemble the circuit on a breadboard.
<!-- fritzing ![image](https://user-images.githubusercontent.com/36605644/184879390-52ac2bb7-0958-44e0-b2be-b1b55e543ef4.png)-->
![image](https://user-images.githubusercontent.com/36605644/184882000-edf07e6d-0606-47c3-8c5c-1ac0ce3edb01.png)

# Programming the test platform





You must install the libraries of your choice. The radio is connected as device 0 on spi 1, and CE is connected to BCM pin 4. So, if you use the RF24 library, the object would look like `RF24 radio(4, 10);`. Interrupt pin is normally disconnected, but with a bit of tinkering it's possible to replace a joystick button with the interrupt pin. Once you have your main executable, you need to make a custom script to run it.
Create a new `.sh` file in `/home/pi/RetroPie/roms/apps` directory. You want to run all dependencies your application needs, and your application at the end. An example bash script can look like:
```
# Not necessary but you can insert any text here
echo "Running my custom application!"

# run an X server in a screen instance
sudo screen -dmS X Xorg -config /etc/X11/X.conf -nocursor :3
export DISPLAY=:3

# run the application
sudo /home/pi/path/to/my/app &
```

You should see the custom script once uploaded!

 