# [g2 Field DAQ User's Guide](https://github.com/g2-field-team/field-daq/wiki/g2-Field-DAQ-User's-Guide)
## [Quick guide for shifters](https://github.com/g2-field-team/field-daq/wiki/Quick-guide-for-shifters)
### Begin of shift
1.Check whether the following pages are opened at g-2-cr-03
* Screen 1: Midas status page for g2-field [g2field-be:8080](http://g2field-be:8080). If not, navigate the web browser (Chromium) to [g2field-be:8080](http://g2field-be:8080)
* Screen 2: DQM pages for g2-field [g2be2:3333/fpsRing](http://g2be2:3333/fpsRing) and [g2be2:3333/trolleyOverview](http://g2be2:3333/trolleyOverview). If not, open two tabs at the web browser (Chromium) and navigate to [g2be2:3333/fpsRing](http://g2be2:3333/fpsRing) and [g2be2:3333/trolleyOverview](http://g2be2:3333/trolleyOverview)
* Screen 3: [Field DAQ Elog Page](https://muon.npl.washington.edu/elog/g2/Field+DAQ/). If not, open one tab at the web browser (Chromium) for it.

2.Navigate to the [Program](http://g2field-be:8080/?cmd=Programs) page using the Program-button on the [Status](http://g2field-be:8080) page. Check whether "Logger" and "mserver" are running (Green). If not, use the start-button in the "Commands" column to start them. The corresponding indicator in the "Running on host" column will turn Green almost immediately.   

3.At the [Field DAQ Elog Page](https://muon.npl.washington.edu/elog/g2/Field+DAQ/), find the most recent entry "Front-end and dqm configuration, (Date), (Manager)". It contains two tables showing at that moment which front-ends and dqm programs are required. Reply to that Elog entry with the form filled (third column).

4.Check whether the required front-ends in the "Front-end and dqm configuration" are running, i.e. check whether they are On (Green) in the Equipment list of the Midas "Status" page

If any of them are not On (Green), Stop the run and navigate to the "Program" page. Check whether the corresponding programs are On (Green) in the "Running on host" column.

If not, use the start-buttons in the "Commands" column to start the corresponding front-end. After clicked the start-button, the indicator in the "Running on host" will turn Yellow and start to count down. After a few seconds, the indicator will turn Green, which means it is running normally. If it turns back to Red again, refer to the Trouble Shooting page for further guides or call experts for assistance. 

4.Check the running status. 
* The rule of thumb is "Whenever the magnetic field is ON, the field DAQ is running." Therefore, if at the beginning of this shift the field is ON but the field DAQ is not running, start a Run. Refer to "Guides for starting a run" for detailed guides.
* If Midas is running, stop the current run and start a new run. (If the magnetic field if Off, do not start a new run.)

5.Check whether the DQM system is running. Navigate to the "Program" page, and check whether the required DQM programs in the "Front-end and dqm configuration" are running (Green).

If anyone of them is not running, use the start-button in the "Commands" column to start it. After clicked the start-button, the indicator in the "Running on host" will turn Yellow and start to count down. After a few seconds, the indicator will turn Green, which means it is running normally. Then, check the corresponding DQM Page and see whether the "Connection indicator" (3 rows of lines at the left end of the second navigation bar) are "Blue and connected". If the program does not start or the "Connection indicator" is still indicating disconnected (Red and disconnected), refer to the Trouble Shooting page for further guides or call experts for assistance.