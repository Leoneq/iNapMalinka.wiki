# System image or manual installation
The recommended way to install the OS onto the Malinka is to install a provided OS image available here. It's as simple as burning the image onto an SD card using your favorite software, and that's all. However, if for any reason you wish to install everything on your pure RetroPie install, this guide will show you what to do.

# Enabling SSH
We want to run the Pi in headless mode, which means without screen or keyboard. To do this, the Pi must connect to Wifi automatically and enable SSH connection. After burning your SD card, you should see a "boot" partition - copy the files "ssh" (note the lack of extension) and "wpa_supplicant.conf". 

![image](https://user-images.githubusercontent.com/36605644/183885306-a4845190-8052-432f-99c8-e1fabf36dc18.png)

![image](https://user-images.githubusercontent.com/36605644/183885343-3791a66a-d178-4ba4-b2a3-7f314704fde1.png)

# Enabling Windows network access (optional)
With this step you'll be able to see your Pi system just like any other folder in Windows, thanks to Samba:

![image](https://user-images.githubusercontent.com/36605644/174090550-65f0df85-4aad-4f81-9251-8a6965279c22.png)

RetroPie comes with built-in Samba and by default there are 4 folders: bios, roms, configs and splashscreens. We will add a 5th one, "root" folder with access to the root directory.
### Windows side
Go to Control Panel, select Programs and "Turn Windows features on or off". Make sure to select "SMB 1.0/CIFS File Sharing Support"
![image](https://user-images.githubusercontent.com/36605644/174090723-aa3f02d4-f284-4862-b5ca-cc15fa04e083.png)
### Pi side
Execute the command: `sudo nano /etc/samba/smb.conf`, or open the file smb.conf manually and add following text at the very bottom of the file:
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
Save, reboot the system and after typing `\\RETROPIE` in File Explorer, the root folder should be visible.
(note: if you want, you can replace the pi user with root: `force user = root`)

![image](https://user-images.githubusercontent.com/36605644/174091651-149f6bf4-ad5f-47d1-b4c9-3563675d831c.png)

# config.txt






