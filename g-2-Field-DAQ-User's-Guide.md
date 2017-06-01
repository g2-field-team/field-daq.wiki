# g-2 Field DAQ User's Guide
## Quick guide for shifters
### Begin of shift
1.Check whether the following pages are opened at g-2-cr-03
* Screen 1: Midas status page for g2-field `g2field-be:8080`. If not, navigate the web browser (Chromium) to `g2field-be:8080`
* Screen 2: DQM pages for g2-field `g2be2:3333/fpsRing` and `g2be2:3333/trolleyOverview`. If not, open two tabs at the web browser (Chromium) and navigate to `g2be2:3333/fpsRing` and `g2be2:3333/trolleyOverview`

2.Navigate to the "Program" page using the Program-button on the "Status" page. Check whether "Logger" and "mserver" are running (Green). If not, use the start-button in the "Commands" column to start them. The corresponding indicator in the "Running on host" column will turn Green almost immediately.   

3.Check whether the following front-ends are running, i.e. check whether the following items are On (Green) in the Equipment list of the Midas "Status" page
* Fixed Probes
If any of them are not On (Green), Stop the run and navigate to the "Program" page. Check whether the following programs are On (Green) in the "Running on host" column.
* Fixed Probes
If not, use the start-buttons in the "Commands" column to start the corresponding front-end. After clicked the start-button, the indicator in the "Running on host" will turn Yellow and start to count down. After a few seconds, the indicator will turn Green, which means it is running normally. If it turns back to Red again, refer to the Trouble Shooting page for further guides or call experts for assistance. 

4.Check the running status. 
* The rule of thumb is "Whenever the magnetic field is ON, the field DAQ is running." Therefore, if at the beginning of this shift the field is ON but the field DAQ is not running, start a Run. Refer to "Guides for starting a run" for detailed guides.
* If Midas is running, stop the current run and start a new run. (If the magnetic field if Off, do not start a new run.)

5.Check whether the DQM system is running. Navigate to the "Program" page, and check whether the following programs are running (Green).
* FPS DQM
If anyone of them is not running, use the start-button in the "Commands" column to start it. After clicked the start-button, the indicator in the "Running on host" will turn Yellow and start to count down. After a few seconds, the indicator will turn Green, which means it is running normally. Then, check the corresponding DQM Page and see whether the "Connection indicator" (3 rows of lines at the left end of the second navigation bar) are "Blue and connected". If the program does not start or the "Connection indicator" is still indicating disconnected (Red and disconnected), refer to the Trouble Shooting page for further guides or call experts for assistance.

### During shift
1.Watch for the following items during the shift. If observing any abnormal behaviors, try trouble shooting or call experts.
* Front-ends (Equipment) on the "Status" page. The required front-ends are listed in the "Shift check list".
* Error messages that shows up on the "Status" page.
* Connection status of the DQM pages. The required DQM pages are listed in the "Shift check list".
* Data rates of front-ends. The normal values are listed in the "Shift check list".
* Disk Level. If the Disk Level is >90%, call experts.

2. Be prepared to start/stop runs as other peole request. Follow "Guides for starting/stopping a normal run".

3. Start a trolley run if scheduled. Follow "Guides for starting/stopping a trolley run".

### End of shift
1.Re-check the front-end status, run status and DQM status. Follow this instructions for "Begin of shift". Inform the next shift any abnormal behaviors. 

2.If the trolley run does not stop, inform the next shift to wait until the end of trolley run before starting the next run. 

### Guides for starting/stopping front-ends
1.Do not start/stop front-ends during a run. Always stop the run and then start/stop front-ends.

2.From the Midas "Status" page, navigate to "Program" page.

3.Click the "Start xxx" button in the "Commands" column. 

4.Wait until the indicator in the "Running on host" column turns green. If an error message pops up, disregard and click "OK".

5.Navigate back to the "Status" page, watch the "Status" of the corresponding equipment. If the color is Purple, it is finishing the remaining initialization. Refresh after a few second and see if it turns Green. If it does not turn Green after 1 minute or turns Red, start trouble shooting or call experts.

6.After the "Status" of that equipment turns Green, proceed to starting a run if needed.

7. Form of equipment name and front-end (Program) name mapping.
|Equipment Name   | Front-end (Program) Name|

|Fixed Probes     | Fixed Probes            |

|TrolleyInterface | Trolley Interface       |

|GalilFermi       | Galil Motion Control    |

|Surface Coils    | Surface Coils           |

|PS Feedback      | PS Feedback             |

|Fluxgate         | Fluxgate                |

|Monitor          | Monitor                 |

### Guides for starting/stopping DQM programs 
### Guides for starting/stopping a normal run
### Guides for starting/stopping a trolley run


## Quick guide for trouble shooting

## User's guide in depth

## User's guide for experts