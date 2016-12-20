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