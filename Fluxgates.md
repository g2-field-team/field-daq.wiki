#Fluxgates

The fluxgate front end reads out three channels each from four semi-mobile fluxgate probes. (Perhaps links to database to record their positions and orientations?) It will acquire from a PCIe DAQ board attached the frontend computer.

##Specifications

###Data rates, volumes, and types

* Data types are arrays of floats along with a header with the start time, date, data rate/size, and any additional parameters.
* Each channel acquires at 8 kSamples/channel/sec, which leads to 32 kB/channel/sec. Number of channels total is flexible, but no more than 32, for a data rate under 1.0248 MB/sec (only 16 channels currently planned, 512 kB/sec)
* Data binned and averaged at frontend before being passed to backend. Bin down to effective sample rate of 2 kSamples/channel/sec. Assuming 24/7 uptime and 16 channels, this leads to ~4 TB per year stored.

###Data integrity, quality control, and alarms

* Data integrity should be maintained with ECC memory.
* System check alarms:
     + channel going to rails
     + excessive variance in measurement 
     + communications problems or loss of communication
* Field alarms:
     + excessive levels of 15/60 Hz or other AC components
     + high rates of field drift
     + large field steps

###Online histograms, trend plots, and control pages

* Time domain plot - combine last several events to form a time domain plot spanning approximately the last hour. Bin and average down to 1 Hz for this plot.
* Frequency domain plot - weighted average last several events' FFTs.

##Frontend

###Requirements

* NIDAQmx Base 15.0 --- installs to /usr/local/natinst/nidaqmxbase
* will need to modify Makefile to reference this location for header files