# System image or manual installation
The recommended way to install OS onto the Malinka is to install a provided OS image available here. It's as simple as burning the image on an SD card using your favourite software, and it's all. However, if for any reason you wish to install everything on your pure RetroPie install, this guide will show you what to do.

# Choosing the OS
The most suitable OS would be RetroPie, although it's possible to install [Raspbian](https://www.raspberrypi.com/software/operating-systems/) or other OS. If you don't want to run custom scripts, you may want to take look at [Lakka](https://www.lakka.tv). In this guide we will use RetroPie as it runs both games *and* custom scripts, and already has builtin many benefits like RetroArch.

Get an image from [here](https://retropie.org.uk/download/) and choose the option for your Pi (probably Zero 2W). Install it on your SD card as you always do, for example with [balenaEtcher](https://www.balena.io/etcher/).

# Enabling SSH
We want to run the Pi in headless mode, that is without screen nor keyboard. To do this, the Pi must connect to Wifi automatically and enable SSH connection. After burning your SD card, you should see a "boot" partition - copy files "ssh" (note the lack of extension) and "wpa_supplicant.conf". 

![image](https://user-images.githubusercontent.com/36605644/183885306-a4845190-8052-432f-99c8-e1fabf36dc18.png)

![image](https://user-images.githubusercontent.com/36605644/183885343-3791a66a-d178-4ba4-b2a3-7f314704fde1.png)

Open the latter file and  update country code, ssid and password. Insert the card into Pi, and after few minutes it should be visible in your local net (you can either log into your router and see connected devices, or use an [IP Scanner](https://www.advanced-ip-scanner.com)). 
Use any SSH of your choice: PuTTy, Bitvise SSH or Windows builtin SSH. 
Log in with password "raspberry", and change it if you want. You should see a screen like this:

![image](https://user-images.githubusercontent.com/36605644/174088933-b08761f4-0888-4aaa-b807-c0eca600544d.png)

# Enabling Windows network access (optional)
With this step you'll be able to see your Pi system as any other folder in Windows, thanks to Samba:

![image](https://user-images.githubusercontent.com/36605644/174090550-65f0df85-4aad-4f81-9251-8a6965279c22.png)

RetroPie comes with built-in Samba and by default there are 4 folders: bios, roms, configs and splashscreens. We will add a 5th one, "root" folder with access to the root directory.
### Windows side
Go to Control Panel, select Programs and "Turn Windows features on or off". Make sure to select "SMB 1.0/CIFS File Sharing Support"
![image](https://user-images.githubusercontent.com/36605644/174090723-aa3f02d4-f284-4862-b5ca-cc15fa04e083.png)
### Pi side
Execute the command: `sudo nano /etc/samba/smb.conf`, or open the file smb.conf manually and add following text:
```
[root]
comment = root
path = "/"
writeable = yes
guest ok = yes
create mask = 0644
directory mask = 0755
force user = pi
```
at the very bottom of the file. Save, reboot the system and after typing `\\RETROPIE` in File Explorer, the root folder should be visible.

![image](https://user-images.githubusercontent.com/36605644/174091651-149f6bf4-ad5f-47d1-b4c9-3563675d831c.png)

# config.txt
In this file we will activate following things:
* auxiliary SPI with two devices,
* disable main SPI,
* change the right screen resolution
Open the file with `sudo nano /boot/config.txt` or open it manually.
### Enabling SPI
The auxiliary SPI is used for the radio and ADC converter. Add `dtoverlay=spi1-2cs` and **make sure to comment** `#dtparam=spi=on`.
We will use custom SPI driver for that.
### Changing screen resolution
Add following lines:
```
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt=480 320 60 1 0 0 0 
```
First line forces HDMI output even if nothing's connected physically. Second and third line forces "blank" display mode, which we define as 480x320@60fps picture.

Save and reboot. `ls /dev/ | grep spi` should output two SPI devices:

![image](https://user-images.githubusercontent.com/36605644/174094449-c7a09ce8-30f8-4da0-b5c7-4ad2e2984d57.png)

Which means everything is set correctly.

# Autostartup

During the boot of the system two files must be started: LCD driver and joystick driver. Open the file rc.local with `sudo nano /etc/rc.local` and add:
```
sudo /home/pi/fbcp-ili9341/build/fbcp-ili9341 &
sudo /home/pi/radio/main &
```
(TODO)

# Installing the X environment

To run custom scripts/apps, you will probably need an X Server unless you need only text mode.
```
sudo apt-get install xserver-xorg
# to test it
Xorg -config /etc/X11/X.conf :3
export DISPLAY=:3
# execute/run apps like xcowsay to test if it works
```








