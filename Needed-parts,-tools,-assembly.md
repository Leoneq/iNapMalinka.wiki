# BOM
The Bill-Of-Materials is included in the repository. You will also need either 4 M2x3 inserts with screws (about 6-7mm long) or M2.5 screws and try to "bite" into the plastic. 4 M1.6 screws will be needed for switch joysticks. You will also need an SD card for you Pi, a 16GB one would do.

# Tools
* soldering station with fine tip
* preferably a hotair station
* common accessories needed for soldering
* solder paste (much)
* isopropanol with esd brush and esd cloth
* even if your sight is good, a magnifier
* 3D printer and preferably ABS filament
* for postprocessing, a dremel with set of drills may be handy

# Assembly
(todo; need to take some pics!)
Solder the 40 pin connector **first**. Solder two positioning pads (and make sure its positioned very well), then solder all pins together. Remember to put **a lot** of soldering paste. Next, take desoldering wire and get all the solder from the pins, which should leave only as much as needed (thus, soldered). Once the process is done, inspect connections very wisely.
If you think you've soldered it well, put some isopropanol on it and clean all soldering paste with brush - even inside the connector. Once you're finished, clean residual paste with ESD cloth.
Solder other connectors, ICs, then passive elements. At the end, solder the Pi. Its surface mount here, so soldering it will be a bit tricky - first you need to secure it with mounting holes, to keep it in place. Each pad needs to be heated up well, it would be best to put the tip inside. Remember about soldering paste. At the end, check the connections with multimeter - if everything's good, you can attach both joysticks, battery and LCD.