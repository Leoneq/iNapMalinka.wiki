
![image](https://user-images.githubusercontent.com/36605644/174112569-7e4b8f17-5a89-4eee-bd9f-1d1006ba0114.png)

# One out of many
iNap Malinka is yet another project of DIY Pi based handhelds. It was mostly created to play games and tinker at once: it can be used as a remote for any projects with the NRF24l01 radio. It has many (probably too many) inputs: two joysticks, abxy and dpad buttons, and even a touch screen, allowing You to design very user-friendly applications. Big screen, small size makes it actually practical and not just "another" gadget.
### Why Malinka?
* extremely small size compared to other pi handhelds
* big, colorful LCD with touch screen (!)
* two joysticks allowing to play more modern games
* NRF24L01 radio makes it a perfect remote!
* only 3 external ICs, without any aux microcontroller
* uses parts of Nintendo Switch
### Why NOT?
* if you're a fan of Steam Deck, this device is probably too small for you
* lack of joystick pushbuttons as well as analog triggers
* many tools needed to assembly, including a 3D printer
* intermediate soldering skills are needed
* uses parts of Nintendo Switch
# Specifications
* 3.5" 480x320 ILI9488 screen with capacitive touch controller
* Raspberry Pi Zero 2W with possible OC
* 1500mAh lipo battery
* dimensions 154x68x12mm (with case)
* two joysticks with 10 bit ADC
* PAM8403 amplifier, mono speaker and stereo headphones
* NRF24L01 radio w/o PA+LNA (but will be)
# Needed tools and skills
The PCB is fully designed within the EasyEDA ecosystem, allowing to order a board along with LCSC components and mount them with JLCPCB service. I do not recommend that option, as this option is quite expensive. The cheapest option is to order the PCB and parts alone, and solder them directly. Most difficult to solder is a 40 pin 0.5mm pitch connector. The case is 3D printed (no acrylic case ew) so it needs to be callibrated well, and some postprocessing may be needed too. To check connections you'll need just a multimeter.
# Programming
To use the radio you'll need to make your own application. You can use anything you need for the input - buttons, joysticks, or touch controls like checkboxes, sliders, or triggers. **This section is still under development!**
# Kits?
I don't plan making any kits to sell, you will need to order all parts by yourself. I provide all links and provide datasheets to all needed components in the BOM.
# I want to contribute!
_You can like, share and subscribe_ the hackaday and thingiverse page to spread the project. If you want to write a tutorial or a guide, or just share some pics, feel free to contact me. This project is opensource, so feel free to modify, improve, 