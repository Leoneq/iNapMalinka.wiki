# System image or manual installation
The recommended way to install the OS onto the Malinka is to install a provided OS image available here (todo!). It's as simple as burning the image onto an SD card using your favorite software, and that's all. However, if for any reason you wish to install everything on your pure RetroPie install, [this guide](https://github.com/Leoneq/iNapMalinka-code) will show you what to do.

# Enabling SSH
After you burned your system image, we need to enable SSH connection and tell Raspberry to which wifi connect. After burning your SD card, you should see a "boot" partition - copy the files "ssh" (note the lack of extension) and "wpa_supplicant.conf". Open the latter file and remember to update your country, SSID and password!

![image](https://user-images.githubusercontent.com/36605644/183885306-a4845190-8052-432f-99c8-e1fabf36dc18.png)

![image](https://user-images.githubusercontent.com/36605644/183885343-3791a66a-d178-4ba4-b2a3-7f314704fde1.png)

# Logging to SSH
If you did this before, log in to your Pi using default login `pi` and password `raspberry`. If not, open your terminal app (I use Windows Terminal) and connect with SSH. You need to know the IP address of your Pi, which you can either check on your router page, or using an [IP Scanner](https://www.advanced-ip-scanner.com/). On Windows, you can connect with `ssh pi@your-pi-address` and then typing in the password. You should see a screen like this:

![image](https://user-images.githubusercontent.com/36605644/185241175-eb9f7878-7004-4f51-9646-326202665b12.png)

Which means everything is set correctly! The last thing to do is to run:
```
sudo apt-get update
sudo apt-get upgrade
```
to fetch latest software, as the source image could be quite old.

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

And that's everything you need if you installed the OS from prepared image. Good luck with the next step!






