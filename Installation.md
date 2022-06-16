
# Installing the OS
The most suitable OS would be RetroPie, although it's possible to install [Raspbian](https://www.raspberrypi.com/software/operating-systems/) or other OS. If you don't want to run custom scripts, you may want to take look at [Lakka](https://www.lakka.tv). In this guide we will use RetroPie as it runs both games and custom scripts, and already has builtin many benefits like RetroArch.

Get an image [here](https://retropie.org.uk/download/) and choose the option for your Pi (probably Zero 2W). Install it on your SD card as you always do, for example with [balenaEtcher](https://www.balena.io/etcher/).

# Enabling SSH
We want to run the Pi in headless mode, that is without screen nor keyboard. To do this, the Pi must connect to Wifi automatically and enable SSH connection. After burning your SD card, you should see a "boot" partition - copy files "ssh" (note the lack of extension) and "wpa_supplicant.conf". 
Open the latter file and  update country code, ssid and password. Insert the card into Pi, and after few minutes it should be visible in your system (you can either log into your router and see connected devices, or use an [IP Scanner](https://www.advanced-ip-scanner.com)). 
Use any SSH of your choice: PuTTy, Bitvise SSH or Windows builtin SSH. 
Log in with password "raspberry", and change it if you want. You should see a screen like this:
![image](https://user-images.githubusercontent.com/36605644/174088933-b08761f4-0888-4aaa-b807-c0eca600544d.png)
