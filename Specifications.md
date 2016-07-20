# Proposed Field DAQ Specifications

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
