- [Field DAQ](#field-daq)
- [3He Probe](#3he-probe)
- [Fixed Probes](#fixed-probes)
- [Fluxgates](#fluxgates)
- [Alarms](#alarms)

# Field DAQ

## Experiment
Will be a git version controlled container for the front-end code and all MIDAS specific code. Submodules will be pulled in for hardware, data definitions, flexible analysis (ART and friends), and possibly more.

### Layout
An example from the current shimming DAQ.
```
├── common - shared, versioned resources
    ├── bin - link executables here, so that we only add one direcotry to PATH
    ├── docs
    ├── scripts
    ├── src - compileable code here, link these into online/offline
    └── submodules - data definitions, hardware classes, analysis classes/libraries
├── offline
    ├── crunchers -> ../common/src/crunchers
    ├── rome-offline-analyzers -> ../common/src/rome-offline-analyzers
    └── rome-processors -> ../common/src/rome-processors
├── online
    ├── arduino
    ├── bin
    ├── display
    ├── frontends -> ../common/src/frontends
    ├── midas-analyzers -> ../common/src/midas-analyzers
    ├── mscb -> ../common/src/mscb
    ├── rome-analyzers -> ../common/src/rome-analyzers
    └── www
└── resources - shared, unversioned resources, all binary data
    ├── data -> /home/data/gm2-nmr
    ├── history - ODB dumps after each run
    └── log - MIDAS, data crunching and front-end log files
```

### ODB Customizations
The ODB will track all the critical parameter for MIDAS as well as parameters for us such as: 
- /Experiment/Run Parameters - User settings for runs such as run type, notes, tags, and configuration
- /Experiment/Settings - More stable settings needed by DAQ components such as multiplexer configuration, network addresses and such
- /Experiment/Status - General status flags for experiment
- /Equipment/<front-end-name>/Settings - Per front-end settings that are not system wide
- /Equipment/<front-end-name>/Status - Per front-end status flags
- /Custom/Path - Full system path to html pages/resources
- /Custom/<page-name> - Relative path to html/js display pages
- /Custom/Data - Subdirectory used as a limited data buffer for display pages (maybe skim average field into ODB)
- /Alias/<link-name> - Basically bookmarks to common resources (Elog, DocDB, et cetera)
- /Script/<script-name> - Shell scripts executable from status page
- /Customscript/<script-name> - Shell scripts executable from html/js pages

All components using the same scheme for configuration/statuses will make the interface more intuitive to users and developers to understand each others code.  It also allows for one standard page to handle all status and one page to handle all configuration.

## Hardware Interfaces
Prefer to make a simple class for hardware interfaces which inherits from a base class of communication type.  In this way it is easy to re-use these classes in debugging tools and utilities.  These will be incorporated in a separate submodule pulled into the DAQ repository.

## Data Interfaces
All data definitions should exist in one header file. All constants should similarly exist in one header file.  In this way we can implement the single source of truth model for analyzers, front-ends and all utilities that want to interface with the data.  This should be a very lightweight codebase that can be pulled into other frameworks, and allows wrappers for other languages such as python or R or even fortran to be written easier.

## Front-ends
Each subsystem in the field DAQ has its own front-end and front-end machine.  It should define its data, configuration and necessary hardware interfaces.

### Data (MIDAS Banks, ART Data Products, C++ structs)
Define a struct(s) for data (or dataproducts as they call them in ART) which are made of simple, raw data types such as floats, ints, shorts and no class methods.  Use ROOT types to make the structs portable to other systems (Double_t, Long64_t, etc.).  This is best coding practice for data types that will be used in lots of different analyzers and by different classes.  And, it makes the inevitable interfacing with other languages and data output types simpler, and helps make the data portable amongst the codebase itself.  Classes can use these types internally, but should not inherit from them.

Additionally each class should have a MIDAS string and a ROOT string defining its structure.

Example:

```c++
struct point_t {
ULong_t timestamp;
Double_t x;
Double_t y;
Double_t z;
};

const char * const point_str_root = "timestamp/U:x/D:y/D:z/D";

const char * const point_str_midas[] = {
"[.]",\
"timestamp = DWORD : 0",\
"x = DOUBLE : 0",\
"y = DOUBLE : 0",\
"z = DOUBLE : 0",\
"",
NULL };
```

### Configuration
Load global configuration and front-end configuration into a boost property_tree using helper method.  This reduces overhead and confusion of making several ODB calls to load configuration.  It makes configuration changes in the ODB such as additional parameters immediately available to the front-ends from the same calls.  This should be done using "/Settings" and "/Equipment/<front-end-name>/Settings" ODB paths.

### Debugging
Prefer the MIDAS logging function, cm_msg(), over print statements.  Print statements should only be used for debugging while developing.  They should be replaced by proper logging functions or deleted before merging with the stable branch. 

## Best Practices
### Coding Style
Uniform coding style is nice, but not strictly necessary.  I propose using [Google's C++ Style Guide](https://google.github.io/styleguide/cppguide.html).  We could also consider using clang-format on all code files with a standard configuration.

### Documentation
We should choose a standard for this.  Doxygen has been proposed. Sphinx is also a popular idea.

# 3He Probe
Place saver

# Fixed Probes

The Fixed Probe Front-End reads out FID signals from 378 fixed probes located around the storage ring.  The waveforms are recorded by two Struck SIS3316 WFDs which are read out over a VME PCIe card.  The probes are split into groups of 20 by location around the ring. Each of which needs its own 24 channel multiplexer and a NIM NMR pulser unit.  An online algorithm will provide power supply feedback to stabilize the field.

## Specifications

### Data rates, volumes and types
- We plan to read out all the probes at a rate around the super cycle of the beam, 1.33 seconds.  We have the option to keep full waveforms at 10 MHz or sparse waveforms at 1 MHz as well full 10 ms waveforms or truncated 4 ms waveforms.  The truncated, sparse waveforms are the primary data structure, but we may want the option to keep full waveforms occasionally. There are is other data in the stream, for example timestamps, but the waveforms account up 99% of the data size.
- If we only took truncated, sparse waveforms, that would put our data rate for 16 bit waveforms at about 4 MB/s.  Over the life of the experiment, assuming 2 years at 100% uptime, we would accrue 250 TB of data.  It's probably not necessary to keep every waveform, but maybe 1 every minute or so is fine.  That cuts the total data down by about a factor of 45.  We could also keep the full 10 MHz waveform every 100 minutes or so, say 2 hours.  That would be our total output at around 6 TB which is completely reasonable.

### Data integrity, quality control, and alarms
- Each data event will have a checksum which gets re-calculated when converting from MIDAS to art
- Quality control can be determined by thresholds in an aggregate probe "health" value
- A notification of trolley runs will have to change the current feedback algorithm
- An alarm will be triggered for:
  - Unexpected changes in signal quality
  - Sudden changes in frequency or integrated changes over some threshold such as double the achievable level of feedback control

### Online history, trend plots, control pages
- All frequency information will be available as:
  - Single probe trend plots
  - Yoke aggregated trend plots
  - Multiple frequency extraction methods
  - Latest values plotted in azimuth
- Waveforms should be viewable as well, perhaps not as interactive plots though as they are many samples.
- Historical current feedback values vs time
- A webpage for configuring the multiplexer/NMR mapping
- A webpage displaying the current running mode and status with a few options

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


# Alarms

## Warning

These are not necessary problems, but should be noted.  The messages should reach the current operator, and maybe the operator should adjust a variable somewhere.  The data pipeline is not affected.

**Requirements**
- display on diagnostic screens
- message should indicate whether action or vigil is suggested
- maybe reference errors or failure that could be related

## Error

An error interferes with data taking and requires software action to fix.  It may be as simple as restarted a front-end or the DAQ or updating connection configurations.

**Requirements**
- display on diagnostic screens
- message should indicate possible required actions
- reference possible associated errors or failures
- log the error somewhere which is read by shift operators and checked by an expert
- possibly contact experts


## Failure

Data taking has stopped and the fix probably requires hardware action to fix.  It might be as simple as restarting the DAQ computers or VME crates, but at this point experts should be made aware and consulted if necessary.

**Requirements**
- display on diagnostic screens
- message should indicate possible required actions
- reference possible associated errors or failures
- log the error somewhere which is read by shift operators and checked by an expert
- contact experts

