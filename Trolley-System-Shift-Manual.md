## Check front-end status
* On the "Status" page, check whether the "TrolleyInterface" equipment is ON (Green color). If not, go to the "Programs" page and click the "Start Trolley Interface" button. Navigate to the ODB subtree "/Equipment/TrolleyInterface/Monitors/Trolley" and refresh. Check if "VMax1" is around 6 and "VMax2" is around 5. **If not, call experts.**
* On the "Status" page, check whether the "GalilFermi" equipment is ON (Green color). If not, go to the "Programs" page and click the "Start Galil Motion Control" button. Then go back to the "Status" page, click the "Trolley Control" button to navigate to the trolley control page. Wait until the "Tensions" in the form "Motor Monitor" start to flicker. **If they do not start flickering after 30s, call experts**.
* Also make sure on the "Status" page, "Fixed Probes", "Surface coils" and "Monitor" are ON (Green color).

## Adjust ODB keys
*  Set the ODB key "/Equipment/TrolleyInterface/Settings/Run Config/Mode" to "Continuous"

## Start a trolley run
After making sure the front-ends are in the good status, click the "Start" button, Fill in the shift crew, shift, quality, and check the systems which are turned ON.

As soon as the run is started, systems will start to take data, but the trolley will not start to move. Click the "Trolley Control" button on the "Status" page to navigate to the trolley control page. Use the Form "Manual Motion Control" To move the trolley. In the "Switches" row, click the "Trolley ON" button to turn on the motors that pulls the trolley. Then in the "Trolley" row, dial in the number of encoder counts for the trolley to go, and click the "Run" button in the same row, third column. A positive number means moving against the beam (CCW), and a negative number means moving with the beam (CW). 100 encoder counts equal 1 cm approximately.

When the trolley motion starts, check the "Motor Monitor" Form and see if the positions are changing and the velocities are around 100. 

## Monitoring the DQM Pages
* Coming soon....

## Stop a trolley run

* After the motion is completed, click the "Trolley OFF" button to turn off the Trolley Motors.
* Stop the run.
* Set the ODB key "/Equipment/TrolleyInterface/Settings/Run Config/Mode" to "Idle"

