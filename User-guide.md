# Layout
The default layout for Malinka:
![btns](https://user-images.githubusercontent.com/36605644/177203624-8cf71078-0306-4fae-aaa0-4d3abce434ba.png)

Additionally:
* quickly press system button to lock/unlock device
* quickly press twice to mute/unmute
* press longer for system shutdown (after some seconds, you can safely switch power off)
* to exit a game, press Start+Select
* to lower the volume, press System+L
* to rise up the volume, press System+R

## Connectors
* plugging in headphones turns speakers automatically off
* USB-C is **only for charging**. It's still preferred to not use a high voltage charger.
* User USB is meant **only for USB peripherals**. Trying to charge the battery from micro-usb will damage it permanently, and the device may even blow up!
* external antenna connector is needed only if you want to use the NRF24L01 module. Any SMA antenna should fit.
* you can connect a monitor/tv through Micro HDMI. Remember to change resolution!

Switching power off while device is running may corrupt some data! Remember to execute system shutdown first.

## System
Upload roms just like on any RetroPie device - either with SFTP, Samba, or just manually. For your own applications, refer to this page.
You can change the buttons if you wish (swap ABXY like other controllers have), just edit /home/pi/scripts/buttons.cfg file.
