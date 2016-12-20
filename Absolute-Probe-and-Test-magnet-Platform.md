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
* Use the "Manual Motor Control" panel to control the positions of each axis. 
* If using "Abs Pos.", enter the **destination coordinate** and click the "Run" button in that row.
* To use the current position as the origin, click the "Define Origin" button.
* If using "Rel Pos.", enter the **distance to travel** in each direction and click the "Run" button in that row.
