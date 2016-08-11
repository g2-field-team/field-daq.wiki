# Front-end Example

Use this as a reference with the [example source code](https://github.com/g2-field-team/field-daq/tree/develop/common/examples/midas-frontend).  Make sure you've [installed dependencies](https://github.com/g2-field-team/field-daq/wiki/Development-Setup) like boost, ROOT, MIDAS, etc. first.

## Directory Layout
The Makefile current expects certain code bits to certain places.
- src - front-end code lives here, all files get compiled into executables
- include - header-only helper functions live here
- obj - helper classes with both .hh and .cxx live here, they will be compiled to an object file and linked
- bin - front-ends executables end up here
- core - symlinks to field-core for front-end data structures

## Data Structures

The core/include directory contains field_structs.hh which defines any data structures that the front-end will write to MIDAS or later be used in art or ROOt.  Defining the data structures is the first step in writing your front-end.  The example is in the [field_structs.hh](https://github.com/g2-field-team/field-daq/blob/master/common/examples/field-core/include/field_structs.hh). Each data structure should define a simple struct, a [ROOT serialization](https://root.cern.ch/doc/master/classTTree.html), and a MIDAS serialization (not in documents, check the examples ([for instance](https://bitbucket.org/tmidas/midas/src/d53d67697f276d87a838a8b1229fb94d91ceb3e5/examples/experiment/experim.h?at=develop&fileviewer=file-view-default)).  Our example is shown below.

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

## MIDAS Definitions

Now we are into the example [front-end file](https://github.com/g2-field-team/field-daq/blob/develop/common/examples/midas-frontend/src/simple_frontend.cxx).

### Front-end Name and Bank Name
This will be used in the MIDAS equipment and ODB paths, so I recommend just setting as a constant like I do in line 30.  Each front-end can have multiple MIDAS banks that it writes which I also define at the top in line 30.  This must be a 4 character c-style string. Try to make it sensible if you can, but 4 letters isn't a lot to work with.

### Bank List
The Bank List starts on line 34, and is only necessary if you are using structs instead of simple data types.  In our instance, we define a point as a struct. Here is the code from the example.

```c++
BANK_LIST trigger_bank_list[] = {
  {bank_name, TID_STRUCT, sizeof(g2::point_t), g2::point_str_midas}
  ,
  {""}
};
```

### Equipment List
The equipment definition starts on line 79 (see [here](https://midas.triumf.ca/MidasWiki/index.php/Equipment_List_Parameters).  This is used internally by MIDAS in initializing the front-end.  In order, the parameters in the example front-end's equipment list do:

```c++
EQUIPMENT equipment[] = 
    {
      {FRONTEND_NAME,   // equipment name 
       { 10, 0,         // event ID, trigger mask 
         "SYSTEM",      // event buffer (used to be SYSTEM)
         EQ_POLLED,     // equipment type 
         0,             // not used 
         "MIDAS",       // format 
         TRUE,          // enabled 
         RO_RUNNING,    // read only when running 
         100,           // poll for 10ms 
         0,             // stop run after this event limit 
         0,             // number of sub events 
         0,             // don't log history 
         "", "", "",
       },
       read_trigger_event,      // readout routine 
      },
      
      {""}
    };

}
```

- set the front-end name to "Simple Frontend"
- set the event_id to 10, used to group event in Logger
- set the channel mask to 0, used to filter events into data channels
- set to use the "SYSTEM" data buffer, this is the main one
- set to zero, not used
- set the data type to "MIDAS", probably won't change this one
- set the front-end status to enabled
- set the readout to only happen while running
- set the max number of events to 0, no limit
- set the number of sub events to 0, no subruns
- turn off history logging
- then put a pointer function to the readout routine

Once again, note that **these are only the initialization parameters.**  They can be changed in the ODB and will not be reset when the front-end restarts.

## Globals

Due to the way MIDAS front-ends are designed, you will often need to declare global variables.  This is mostly fine as these are at a global scope in the final executable, and if the same name is used in a subscope, they will be shadowed and not used.  To be safe though, I recommend incapsulating your globals in an anonymous namespace as I do in line 104.

## User functions

There are several functions that the user need to define for the front-end. I've stacked them by scope below.  The typical usage is in parentheses.

- frontend_init() - nothing in example (normally initialize data buffers, threads, that kind of thing)
  - begin_of_run() - load settings from ODB (load configuration, clear data buffers, etc.)
    - poll_event() - chooses at random whether to generate an event (tell MIDAS whether or not to call the readout routine)
    - read_trigger_event() - generate a random point and create bank (grab data from hardware and ship a MIDAS bank)
  - end_of_run() - nothing (any last details to clean up before the next run)
- frontend_exit() - nothing (clear all allocated parameters and data)

# Analyzer Example (Under Development)