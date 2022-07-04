# Adding more hardware
Since there is some space left (not much, but still), you can still connect almost any module via I2C. These pins are already used for touchscreen, but because every I2C device has its own address, you can connect more devices. Solder wires at the bottom side of the board to SDA and SCL pads, also C16 for power. Example modules can be pressure/temperature sensors, a small OLED screen, colour sensor or just an expander. 
Access the hardware with your library or choice in your application.

# Changing the case
If you want to change the case then you can use .3mf or .f3d if you have Fusion. Remember to visit EasyEDA archive too, where you can find exact positions of buttons and joysticks on the PCB - just in case you'd like to design your own case from scratch. A common non-printed choice is lasercut plexi or wood. An expensive option would be CNC milling.

# Software changes
You can try to improve, change or add more functions to the main driver. For that, you'll need to build it from source.
#TODO
