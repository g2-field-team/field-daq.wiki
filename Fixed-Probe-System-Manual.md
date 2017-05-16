The Fixed Probe System includes 378 pNMR Probes, 20 UW Multiplexers, 20 pNMR Pulser Modules, a SIS3316 Waveform Digitizer, a SIS3302 Waveform Digitizer, and an Acromag A9660 Carrier Board with 4 IP470a Digital IO Cards.

- [Hardware](#hardware)
  - [Multiplexer](#multiplexer)
  - [pNMR Pulser](#pnmr-pulser)
  - [SIS-3302](#sis-3302)
  - [SIS-3316](#sis-3316)
  - [VME Crate](#vme-crate)
  - [Debugging Tools](#debugging-tools)
 
- [Fixed Probe Front-End](#fixed-probe-front-end)
  - [Operation](#operation)
  - [Config](#config)
  - [Output](#output)
  - [Debugging Tools](#debugging-tools)

- [Fixed Probe DQM](#dqm)

# Hardware

## Multiplexer
### Attributes
- 24 channels
  - 4 cables - power, db-9 dio, signal in, signal out
  - detail
    - configure using Acromag DIO
    - bit mask for (31 - n) ==  channel n
    - software classes - AcromagIp470a, MuxController, DioTrigger

## pNMR Pulser
### Attributes
- LEMO
  - trigger in - TTL pulse starts pi/2 pulse
  - pulse out - pi/2 pulse sent to mux
  - pulse in - probe signal in from mux
  - digitizer - FID signal out to WFD
  - Other I/O
    - reference clock in
      - 61.74 MHz
      - used for pi/2 pulse and mixing down
  - knobs
    - pi/2 pulse - adjust length
    - amplitude of reference signal -> pi/2 pulse amp
  - switch
     - internal vs external timing
     - open to possible tuning of pi/2 pulse by FPGA sequencer

## SIS 3316
### Attributes
- 16 channels
  - 16 bits
  - 10 V peak-to-peak range
- sampling rate
  - 10 MHz when clock ref input used
  - adjustable internal oscillator
  - 12.307 MHz when oscillator params (hs = 5, n1 =80)
- LEMO panel
  - first left column - clock in
  - second left column - trigger in
  - right column - corresponding output
### Configuration
```
{
  "base_address" : "0x20000000",
  "enable_ext_trg" : true,
  "enable_int_trg" : true,
  "invert_ext_trg" : false,
  "enable_ext_clk" : false,
  "oscillator_hs" : 5,
  "oscillator_n1" : 80,
  "io_tap_delay" : 4128,
  "set_voltage_offset" : true,
  "dac_voltage_offset" : 32768,
  "pretrigger_samples" : 6143
}
```

## SIS 3302
### Attributes
- 8 channels
  - 16 bits
  - 20 V peak-to-peak
- sampling rate
  - several internal settings
  - 10 MHz internal used
- LEMO panel
  - first left column - clock in
  - second left column - trigger in
  - right column - corresponding output
### Configuration
```
{
  "base_address" : "0x60000000",
  "user_led_on" : true,
  "invert_ext_lemo" : false,
  "enable_int_stop" : true,
  "enable_ext_lemo" : true,
  "enable_ext_clk" : false,
  "int_clk_setting_MHz" : 10,
  "start_delay" : 0,
  "stop_delay" : 0,
  "enable_event_length_stop" : true,
  "pretrigger_samples" : 2047
}
```

## VME Crate
- device path
  - sis1100 kernel module must be installed
  - /dev/sis1100_00remote
- addresses
  - 0x20000000 - SIS3316 (SN-165)
  - 0x70000000 - SIS3316 
  - 0x60000000 - SIS3302
  - 0x00000000 - A9660

## Debugging Tools
- most found in ~/Applications/field-utils/
- WFD - ~/Applications/field-utils/wfd
  - test programs that trigger and record a csv of data from WFDs
  - loads local json files from `./config/`
  - `./bin/sis_3302_0`
  - `./bin/sis_3316_0`
  - `./bin/sis_3316_1`
- DIO - ~/Applications/field-utils/dio
  - test programs for setting multiplexers and triggering
  - adapt by lightly editing files in `./src`
  - `./bin/trigger_test`
  - `./bin/set_mux_ch`
- VME - ~/Applications/field-utils/vme
  - these can be useful for testing if WFDs are connecting or responding or if the crate is on at all
  - can also use `dmesg | grep sis1100` to check if crate is on (check if last LINK status was up or down)
  - `./bin/vme_read <hex-address>`
  - `./bin/vme_read16 <hex-address>`
    - needs to be used for Acromag
- logs
  - many (not all) log messages
  - check `/var/log/g2field/vme-hw.log`

# Fixed Probe Front-End

## Operation

This works for the absolute calibration fixed probes as well.  Just replace `fixed-probes` with `abs-fixed-probes`.

#### Launching
- Connect with experiment on g2field-be
  - automatic from g2field-be
    - with `start_frontend.sh` script in `online/bin`
    - edit the EXPT_FE array variable in the file `common/.expt-env`
    - will launch the front-end in a screen on g2field-fe2
    - launch from the midas control webpage by going to programs and using start
  - manual from g2field-fe2
    - launch from the command line with `fixed-probes -e g2-field`
      - note that this may fail if the MIDAS_SERVER_HOST environment variable is not set
      - in that case use `fixed-probes -e g2-field -h g2field-be`

#### Hardware Sequence
- All multiplexers configured by Acromag DIO
- TTL triggers produced by Acromag DIO
  - trigger pi/2 pulse in pulser modules
  - trigger WFDs
- pulser modules
  - TTL pulse initiates pi/2 pulse
    - tunable knob
  - switches line to reference frequency for ~4 us
    - signal in pulse out line
    - short dead time, ~10 us
  - switches line back to raw FID signal
    - signal pulse in line
  - FID signal fed through amplifier
    - amplitude tunable
    - signal in pulse out
- Waveform digitizers
  - TTL trigger timed to digitize FID
  - rate around 10 MHz (exact if reference freq used)

## Config

All the configuration is contained within the ODB.

### `Key: /Equipment/Fixed Probes/Common`
- standard MIDAS front-end configuration
- shouldn't need to change
- see [here](https://midas.triumf.ca/MidasWiki/index.php//Equipment_ODB_tree#Common_subtree) for more information

### `Key: /Equipment/Fixed Probes/Settings`
An example of the configuration tree in JSON format is shown below.
```
{
  "output" : {
    "write_midas" : true,
    "write_root" : true,
    "root_path" : "/home/newg2/Applications/field-daq/resources/root",
    "root_file" : "fixed_probe_run_%05i.root",
    "write_full_waveform" : false,
    "full_waveform_subsampling" : 100
  },
  "config" : {
    "mux_sequence" : "/Settings/NMR Sequence/Fixed Probes/",
    "mux_connections" : "/Settings/Hardware/mux_connections/",
    "fid_analysis" : "/Settings/Analysis/online_fid_params/"
  },
  "devices" : {
    "sis_3302" : {
      "sis_3302_0" : "/Settings/Hardware/sis_3302/0/"
    },
    "sis_3316" : {
      "sis_3316_0" : "/Settings/Hardware/sis_3316/0"
    },
    "dio_triggers" : {
      "trg_0" : "/Settings/Hardware/dio_trigger/0",
      "trg_1" : "/Settings/Hardware/dio_trigger/1",
      "trg_2" : "/Settings/Hardware/dio_trigger/2"
    }
  },
  "min_event_time" : 50000,
  "max_event_time" : 200000,
  "mux_switch_time" : 15000,
  "analyze_fids_online" : true,
  "use_fast_fids_class" : true,
  "simulation_mode" : false,
  "generate_software_triggers" : true,
  "recrunch_in_fe" : false
}
```

Explanations for the less obvious parameters
- output.write_full_waveform - save a copy of the 10 MHz FID in the local root file (not MIDAS for now)
- output.full_waveform_subsampling - number of waveforms to skip between saving long form waveforms
- min_event_time - used by nmr_sequencer as min time to wait after getting event for all WFDs to have events
- max_event_time - similar but more important, this is the max time waited before dropping the event if all WFDs don't have data
- mux_switch_time - enforced dead time after switching mux channels, might be able to sequence faster with proper tuning
- analyze_fids_online - turns on analysis switch in nmr_sequencer, note that this uses full 10 MHz sampled FIDs
- use_fast_fids_class - forces nmr_seqeuencer to only do zero crossing, probably don't want to change this
- simulation_mode - turn off hardware communication and ship ideal FIDs
- generate_software_triggers - hopefully remove when WFDs are fixed, forces front-end to use software triggers with poor timing stability
- recrunch_in_fe - can turn on online analysis of decimated waveforms in front-end, probably don't want this until phase fit method works with GPU

### `Key: /Settings/NMR Sequence/Fixed Probes`
A set of directories, one for each multiplexer, and a set of active channels for each multiplexer with an array index for each one.  The array index places it into the conglomerated data product.  A small example of the format is shown below.
```
{
  "mux_01": {
    "ch_01": 0,
    "ch_02": 1,
    "ch_03": 2,
    "ch_04": 3
  },
  "mux_02": {
    "ch_01": 4,
    "ch_02": 5,
    "ch_03": 6,
    "ch_04": 7
  }
}
```

### `Key: /Settings/Hardware/mux_connections`
A list of all multiplexers and the configuration of the associated WFD. For example see `mux_01`:
```
{
  "wfd_name" : "sis_3316_0",
  "wfd_chan" : 0,
  "dio_board_id" : "a",
  "dio_port_num" : 0
}
```

## Output
### MIDAS
Serialized c structs are written to MIDAS Banks with the bank name "FXPR".  One should use the Fixed Probe Unpacker module to turn them into art files for art analysis modules.  More converters are planned to produce ROOT files and skimmed CSV files from the raw MIDAS data. Running the art modules will be covered later in [the art section](#art).

### ROOT
The standard output from this front-end is a MIDAS bank defined in [field-core](https://github.com/g2-field-team/field-core/blob/master/include/field_structs.hh).  If the write_root flag is true, then the front-end will also produce a local ROOT file with the data structure directly written out.  The tree can be attached with just a few lines of c code.

```c++
TFile *pf = TFile('resources/root/fixed_run_%05i.root');
TTree *pt = (TTree *)pf->Get("t_fxpr"); // 4 letter bank name is suffix

g2field::fixed_t data;
pt->SetBranchAddress("fixed", &data.sys_clock[0]);
pt->GetEntry(0); // Set data to the first entry.
```

Or, the data can be attached directly from the command line for easy plots and exploration. For example to plot the 100th FID of the 100th probe, one could do:
```
root -l '/data/g2-field/root/fixed_run_%05i.root'
t_fxpr->Draw("trace[99]:Iteration$", "Entry$==99")
```

## Debugging Tools
- midas.log
  - visible through the mhttpd status page
  - also located in `g2field-be:~/gm2Data/`
- other logs that might be of use
  - `/var/log/fixed-probes.log`
  - `/var/log/vme-hw.log`
- raw output 
  - attach to screen
  - on g2field-fe2 do: `screen -r g2-field.fixed-probes`

Hopefully one of these provides a useful clue when things have gone wrong.

# DQM
## Launching
No launch scripts currently.  That will come later after merging different field DQMs.  For now, the preference is to launch the node server and dqm separately in screens.  **Note: these instructions will change.** After logging in to g2field-fe2:
```
cd ~/Applications/field-daq/common/src/art/
source localProducts*/setup
. mrb s

cd srcs/gm2dqm/node
screen -S g2-field.fps-node
node indexFixedProbe.js
screen -d g2-field.fps-node

cd ~/Applications/field-daq/common/fcl
screen -S g2-field.fps-publisher
gm2 -c fps_pub_online.fcl
screen -d g2-field.fps-publisher
```

A few more notes, only use `screen -S` if you need to create the screen.  And, you can also detach with `ctrl-a a` instead of `screen -d`.

## Viewing
The DQM pages should now be visible from g2field-fe2:3334.  There are three different monitor pages: ring display, yoke display, and probe display.  Take some time to get familiar with each of them.

### Ring
- graphic depicting probe health for all 378 fixed probes
  - outer probe in each location is the top probe (can choose to display only top or bottom from left panel)
- monitor flags for average freq, number of health probes, run statuses
- plot of pNMR frequency all around the ring

### Yoke 
- separate graphics depicting probes from the top yoke and bottom yoke
- corresponding FIDs as static images on the right
- NMR frequencies over the yoke on the bottom

### Probe
- full FID plot
- trend plots of frequency, health, fid duration

# art
The first step to running the art modules is setting up the art environment on g2field-fe2.  Once on the machine:

```
cd ~/Applications/field-daq/common/src/art/
source localProducts*/setup
. mrb s

# Run the unpacker with something like this
gm2 -c fps_unpacker.fcl -s data/midas/run00112_00.mid.gz -o output/art/fps_run_00112.root

# Run the simple analyzer (and move plot file) with something like this
gm2 -c fps_analyzer.fcl -s output/art/fps_run_00112.root
mv fps_analyzer.root output/plots/fps_freq_run_00112.root
```