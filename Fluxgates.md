#Fluxgates

The fluxgate front end reads out three channels each from four semi-mobile fluxgate probes. (Perhaps links to database to record their positions and orientations?)

##Specifications

###Data rates, volumes, and types

* Data types are arrays of floats along with a header with the start time, date, data rate, and any additional parameters.
* Each channel acquires at 10 kSamples/sec, which leads to 40 kB/channel/sec. Number of channels total is flexible, but no more than 32, for a data rate under 1.28 MB/sec (likely ~1/2 that)
* Data can be averaged at the backend before being stored. Bins of 10 give an effective sample rate of 1 kSamples/sec, 4 kB/channel/sec, and under 128 kB/sec total. Assuming 24/7 uptime, this gives ~4 TB per year of stored data.

###Data integrity, quality control, and alarms

###Online histograms, trend plots, and control pages