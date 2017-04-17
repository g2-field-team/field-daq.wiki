### Connecting to the backend (g2field-be)
"mhttpd" should be always running on g2field-be. If you are using any control room desktops, put `g2field-be:8080` to the address bar of the browser, and the Midas status page will show up. If not, ssh to g2field-be and check if mhttpd is running well. If you are using your laptop (on the fgz network), ssh to g2field-be and forward the 8080 port: `ssh -L8080:localhost:8080 newg2@g2field-be`. If you are not on fgz network, ssh through `G2Muon@g2gateway01.fnal.gov`. (kinit before you run ssh)

### Start Hardware
The Galil Controller is at the bottom of the Surface Coil Rack. There is only 1 switch on the front panel. Flip (pull out and flip) the switch to the "ON" position, and the Green Power LED should be ON. The two Red Error LEDs will be ON for ~1 second, and then automatically turn OFF. This is the normal behavior. 

### Start frontend
The Galil system will forget the previous positions of the motors, so before connecting to the Galil system, go to the "Trolley Contol" Page (A button from the "Status" page) and record the Positions for the fishing line and the signal cable. Put those values to the corresponding "Define Position" fields. (Do not click the "Define Positions" button yet!) 

Then navigate to the "Programs" page from the "Status" page, click the "Start Galil Motion Control" button. The status bar of this frontend will turn into Green shortly. It takes more time for the frontend to fully initialize, so navigate to the "Trolley Control" page, and wait until the "Tensions" start to update. (The tension values will fluctuate due to noise.) At this moment, the "Positions" of the motors should also be updated to values close to 0. Click the "Define Positions" button, and the "Positions" for both the fishing line and the signal cable will update to the value you put in.

### DAQ operations
When the frontend is turned ON, use the control page to drive the trolley. First, click the "Trolley ON" button in the first row of the "Manual Motion Control" form. Then use ONLY the second row of the "Manual Motion Control" form. Write into the field the distance to go (+ is counter clockwise, - is clockwise), and click the "Run" button. (For Non-expert, DO NOT use the third row.) 

The motion can be controlled regardless of the run conditions. In order to write data to disk, you need to start a Run in the status page. Usually, start a run, use the control page to drive the trolley, then stop the run when the motion is completed. 

When the trolley is moving, keep an eye on the tensions to see if they are between 400 and 800, and see if the velocities are around 100. If you see anything abnormal on the control page or the trolley is stuck, click the "Abort" button. If all things are frozen, switch the Galil Controller OFF and call me (206 607 7689).

