If your device isn't working properly, you should find a solution here.
# Display
### The display isn't working, but the Pi is.
First of all, check that you've soldered the FPC connector right. There's a very high chance that even though it looks ok, it may be not soldered properly. Try to solder it again and check connections with multimeter. 
### The display is white and doesn't display anything
It could be either connection or software problem. If you're sure that connector and Pi are soldered properly, the driver may simply not load. Ensure that:
* there's a path specified to it in file ``/etc/rc.local``
* there's a file at the specified path
* the file has permission to run: ``sudo chmod 777 (file)`` should work.
You can try to run the driver manually with ``sudo (file) &``.
### The display flickers and shows artifacts.
That means your display isn't as fast as others are. Sadly all you can do is to rebuild the driver with lower higher speed divider - you may want to read the official driver guide here.
### The touch panel isn't working at all
Type in `dmesg | grep ft` to show all boot messages related to `ft`. If you get something like this:

![image](https://user-images.githubusercontent.com/36605644/184615500-f7f3165c-e277-4038-818f-9344faba2e4f.png)

Your touch panel isn't connected properly. Check once again if your ribbon is attached properly and connector soldered as it should be.

# Raspberry Pi
### The Pi doesn't boot
Make sure that more than 3.3v are applied to 5v pins - a charged battery should provide 4.2v. Remember to flip the switch, insert SD card, and again, check connections.
# Sound
### There's no sound!
Check again your config.txt file. You should see a headphone device after typing in ``aplay -l`` command.
If you still don't get any sound, check connections, and type in ``alsamixer`` to change the volume manually. If you're sure all of that is correct, check your speakers, amplifier, try to detect where signal is lost.
### The sound is awful
Type in `alsamixer -D equal` to show an equalizer:
![image](https://user-images.githubusercontent.com/36605644/184619747-9fd937f4-7800-425d-b8d4-08418372dd03.png)
While playing a sound, adjust it as needed.

# Buttons and joysticks
### Buttons are laggy
Make sure that button contacts are clean, wipe them with IPA alcohol again. If you feel they're not working well, it may be a poor print quality or lack of postprocessing.
### Buttons aren't working at all
That means that the driver didn't load. Ensure that:
* there's a path specified to it in file ``/etc/rc.local``
* there's a file at the specified path
* the file has permission to run: ``sudo chmod 777 (file)`` should work.
Try to run the driver manually with ``sudo (file) &``.
### Buttons are swapped
You can re-assign them by resetting configuration in EmulationStation. You can do it with retropie-config script.
### Joysticks are going crazy on their own!
If you didn't use old joysticks that possibly could have drift problems, it's probably a bad connection. You can check this by pressing a finger on joystick connector - if the behaviour changes, then try to reconnect joystick. **Do it very carefully, those carbon paths are very fragile.**
If you think it's too late then try cutting a little bit of them. The connector should "catch" unused pad, but still, you may want to consider the replacement of bad joystick.
### L and R buttons arent performing really well
Remember to check the print quality and make some good postprocessing - just try them before final assembly, if there's still something more to trim. You may also want to add a little spring so the button would always jump back.