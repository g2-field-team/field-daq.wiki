##Prerequisite
* Development environment is configured
* cvmfs, ups system installed, and gm2 v7 environment is configured
* Front-ends for absolute probe and test magnet platform are compiled
* ODB settings for the absolute probe and test magnet platform front-ends are initialized

##Test magnet platform
* Make sure the mhttpd and mlogger are running
* Open the status page in Firefox: https://localhost:8443
* Open a new terminal, go to directory `~/Applications/g2-field/common/src/frontends/bin` and run `gail-platform`.
* Click the "Absolute Probe Control" button and enter the control page
* The right panel are monitors of all motors
* Use the "Manual Motor Control" panel to control the positions of each axis. Manual control **does not** require Midas to be in the "running state".
* If using "**Abs Pos.**", enter the **destination coordinate** and click the "Run" button in that row.
* To use the current position as the origin, click the "Define Origin" button.
* If using "**Rel Pos.**", enter the **distance to travel** in each direction and click the "Run" button in that row.
* Use the "Auto Motor Control" panel for configuring the platform motion in a Field-scanning run. Put the **step sizes** in each "Rel Pos." entry, and **Number of steps** in each "Step Number" entry. Click the "Set" button to load these settings to odb so that Midas will implement them during a Field-scanning run. The motion will start when a run is started.
* The Platform will stop at a "n by n by n by n" array of points, and execute the NMR-DAQ at each position. It will return to origin at the end of the run 

##Absolute probe 
* Make sure the Midas on the back-end machine is running, RCP configurations are correct, and mserver is running
* ssh to the gm2cal machine from the back-end, go to directory `~/Applications/g2-field/common/src/frontends/bin`and run `abs-probe`. Check if the "Absolute Probe" shows up in the equipment list at the back-end
* Use the "Absolute Probe Control" page to enter all the abs-probe related settings, click the "Load to Odb" button after entering all necessary fields
* Use the odb sub-tree "/Equipment/AbsoluteProbe/Settings" to set up the run for different purposes.
--"NMRProbe Program Dir" should points to the directory where the "input" directory and "data" directory (or there symbolic links) reside.
-- If measuring the field at the same place during a run, set "Scanning Mode" to "n". If scanning the field at an array of positions, set "Scanning Mode" to "y"
-- If "Simulation switch" is "n", the NMR-DAQ will execute. If "Simulation switch" is "y", the NMR-DAQ will not execute, and Midas only looks for the current "summary.dat" in David Flay's data directory, read the data files according to "summary.dat" and send the data read to the midas data stream.
-- The measurements will stop after executing the NMR-DAQ (or read the "summary.dat" file) "Flay Run Number Limit" times. Midas will still be in the "running" mode, so the user has to stop the run manually after all measurements are done.