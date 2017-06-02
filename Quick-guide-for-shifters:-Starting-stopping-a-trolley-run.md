# [g2 Field DAQ User's Guide](https://github.com/g2-field-team/field-daq/wiki/g2-Field-DAQ-User's-Guide)
## [Quick guide for shifters](https://github.com/g2-field-team/field-daq/wiki/Quick-guide-for-shifters)
### Guides for starting/stopping a trolley run
* Preparation before a trolley run

1.Check whether the "TrolleyInterface" and "GalilFermi" are On (Green) in the "Status" page. If not, follow "Guides for starting/stopping front-ends" to start them. If they cannot be successfully started, start trouble shooting or call experts.

2.Check whether the "Trolley DQM" is On (Green) on the "Program" page. If not, follow "https://github.com/g2-field-team/field-daq/wiki/Quick-guide-for-shifters:-Starting-stopping-DQM-programs" to start it. If they cannot be successfully started, start trouble shooting or call experts.

3.Navigate to the "Trolley Control and Monitor" page by clicking the button "Trolley Control" on the Midas "Status" page. It is suggested opening a new tab in the browser for it.

4.Make sure the "Run Mode" is selected as "Continuous", and click "Set" button in the "Trolley Setting" form.

* Start a trolley run
1.Click the "Start" button on the Midas "Status" page. Another page will pop up. Fill the form, and click "OK". Remember to check boxes for the front-ends that are On.

3.Watch for the run status. After a few seconds, the "Run status" indicator should say "Run xxx Running" and turns Green. If not, start trouble shooting or call experts.

4.Watch for Error messages on the "Status" page. If there are any, navigate to the "Messages" page for details.

5.Move the trolley using the "Trolley Control and Monitor" page. Use the Form "Manual Motion Control" to move the trolley. 
** In the "Switches" row, click the "Trolley ON" button to turn on the motors that pulls the trolley. 
** Then in the "Trolley" row, dial in the number of encoder counts for the trolley to go, and click the "Run" button in the same row, third column. A positive number means moving against the beam (CCW), and a negative number means moving with the beam (CW). 100 encoder counts equal 1 cm approximately.

When the trolley motion starts, check the "Motor Monitor" Form and see if the positions are changing and the velocities are around 100.


* During a trolley run
* Stop a trolley run