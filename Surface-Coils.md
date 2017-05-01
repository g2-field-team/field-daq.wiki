# Beaglebone Setup

The surface coils are controlled by driver boards which sit in crates. Each crate includes a beaglebone which is used as a controller and communicates with the frontend. The crate is turned on by the switch at the top, but you must also turn on the 12V power, the 4th switch from the right on the bottom panel. Press the small black button above the ethernet port on the beaglebone (the beaglebone is on the left side of the crate) to turn it on. It will start a series of blinking blue lights and is fully booted when one single blue light remains flashing.

The next few steps should be done automatically soon, but for now, must be done by hand. Ssh to the beaglebone and port forward by `ssh -R 5550:127.0.0.1:5550 -R 5551:127.0.0.1:5551 root@192.168.2.2#` where #=1-6. After a bootup, a couple of scripts need to be run on each beaglebone. You must run `SetIO.sh` followed by `SetupAll.sh` which will initialize all of the driver boards. Don't worry if you see some errors, this will happen if for any slot without a card installed. Finally run `python beaglebone_#.py` which is the program that directly communicates with the frontend (until a run starts, you'll see error messages about not being able to connect to the ports).

# Coil/Crate Layout

The hardware layout (how the 200 coils map to the driver boards) is stored in the odb under "/Settings/Hardware/Surface Coils/". The data is also stored on g2field-be at `~/Applications/field-daq/online/SurfaceCoilConfiguration/JsonFiles/HardwareLayout.json`. In the case that something changes about the layout, this json file needs to be updated. Then while in the python environment (type `pyenv`) run `python ~/Applications/field-daq/online/SurfaceCoilConfiguration/SetODBHardware.py`. Because the hardware layout is read by the frontend during its initialization process, the surface coil frontend will need to be restarted for changes to take effect.

# Setting Currents

Currents are set in the odb under "/Equipment/Surface Coils/Settings/Set Points". These are read at begin of run so a new run must be started each time the currents change (for now. I plan to have the frontend check for changes in the future).

# Monitoring

Currents and driver board channel temperatures can be monitored in the ODB under "/Equipment/Surface Coils/Settings/Monitoring". There are keys for current and temperature health which will be set to false if a current is different from its set point by more than a specified amount or if a temperature exceeds a maximum value. This will set an alarm and the key "Problem Channel" will tell you which channel is the issue.