# Beaglebone Setup

The surface coils are controlled by driver boards which sit in crates. Each crate includes a beaglebone which is used as a controller and communicates with the frontend. The crate is turned on by the switch at the top, but you must also turn on the 12V power, the 4th switch from the right on the bottom panel. Press the small black button above the ethernet port on each beaglebone (the beaglebone is on the left side of the crate) to turn it on. It will start a series of blinking blue lights and is fully booted when one single blue light remains flashing.

Upon bootup, each beaglebone runs its setup scripts and then starts running the python script that communicates with the frontend. Every minute it checks that this python script is still running and if it has crashed for some reason, it restarts it.

If for some reason you need access to a beaglebone or you need to start scripts manually, ssh to the beaglebone by `ssh root@192.168.2.2#` where #=1-6. The setup scripts, located in the root directory, are `SetIO.sh` and `SetupAll.sh`, which must be run in that order. You can check whether the python script is running by `ps auxw | grep beagle`. You are looking for something like "beaglebone#zmqworker". If it is not running, start it with `python beaglebone_#.py`. Note that if the frontend hasn't been initialized, you'll see error messages about not being able to connect to some ports. This should stop once the frontend is initialized.

# Coil/Crate Layout

The hardware layout (how the 200 coils map to the driver boards) is stored in the odb under "/Settings/Hardware/Surface Coils/". The data is also stored on g2field-be at `~/Applications/field-daq/online/SurfaceCoilConfiguration/JsonFiles/HardwareLayout.json`. In the case that something changes about the layout, this json file needs to be updated. Then while in the python environment (type `pyenv`) run `python ~/Applications/field-daq/online/SurfaceCoilConfiguration/SetODBHardware.py` to update the ODB. Because the hardware layout is read by the frontend during its initialization process, the surface coil frontend will need to be restarted for changes to take effect.

# Setting Currents

Currents are set in the odb under "/Equipment/Surface Coils/Settings/Set Points". These are read at begin of run so a new run must be started each time the currents change (for now. I plan to have the frontend check for changes in the future).

# Monitoring

Currents and driver board channel temperatures can be monitored in the ODB under "/Equipment/Surface Coils/Settings/Monitoring". There are keys for current and temperature health which will be set to false if a current is different from its set point by more than a specified amount or if a temperature exceeds a maximum value. This will set an alarm and the key "Problem Channel" will tell you which channel is the issue.