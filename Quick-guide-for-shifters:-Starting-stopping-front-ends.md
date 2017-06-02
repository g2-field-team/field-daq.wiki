# [g2 Field DAQ User's Guide](https://github.com/g2-field-team/field-daq/wiki/g2-Field-DAQ-User's-Guide)
## [Quick guide for shifters](https://github.com/g2-field-team/field-daq/wiki/Quick-guide-for-shifters)
### Guides for starting/stopping front-ends
* Start a front-end

1.Do not start/stop front-ends during a run. Always stop the run and then start/stop front-ends.

2.From the Midas "Status" page, navigate to "Program" page.

3.Click the "Start xxx" button in the "Commands" column. 

4.Wait until the indicator in the "Running on host" column turns Green. If an error message pops up, disregard and click "OK".

5.Navigate back to the "Status" page, watch the "Status" of the corresponding equipment. If the color is Purple, it is finishing the remaining initialization. Refresh after a few second and see if it turns Green. If it does not turn Green after 1 minute or turns Red, start trouble shooting or call experts.

6.After the "Status" of that equipment turns Green, proceed to starting a run if needed.

7.Watch for Error messages on the "Status" page. If there are any, navigate to the "Messages" page for details. 

8.Form of equipment name and front-end (Program) name mapping.

|Equipment Name   | Front-end (Program) Name|

|Fixed Probes     | Fixed Probes            |

|TrolleyInterface | Trolley Interface       |

|GalilFermi       | Galil Motion Control    |

|Surface Coils    | Surface Coils           |

|PS Feedback      | PS Feedback             |

|Fluxgate         | Fluxgate                |

|Monitor          | Monitor                 |

* Stop a front-end

1.Do not start/stop front-ends during a run. Always stop the run and then start/stop front-ends.

2.From the Midas "Status" page, navigate to "Program" page.

3.Click the "Stop xxx" button in the "Commands" column. 

4.Wait until the indicator in the "Running on host" column turns Red.

5.Navigate back to the "Status" page, watch the "Status" of the corresponding equipment. It should also turns Red.

6.Watch for Error messages on the "Status" page. If there are any, navigate to the "Messages" page for details. 