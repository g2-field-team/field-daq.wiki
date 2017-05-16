The Fixed Probe System includes 378 pNMR Probes, 20 UW Multiplexers, 20 pNMR Pulser Modules, a SIS3316 Waveform Digitizer, a SIS3302 Waveform Digitizer, and an Acromag A9660 Carrier Board with 4 IP470a Digital IO Cards.

- [Hardware](https://github.com/g2-field-team/field-daq/wiki/Fixed-Probe-Manual#hardware)
- [Fixed Probe Front-End](https://github.com/g2-field-team/field-daq/wiki/Fixed-Probe-Manual#fixed-probe-front-end)
  - [Config](https://github.com/g2-field-team/field-daq/wiki/Fixed-Probe-Manual#config)
  - [Operation](https://github.com/g2-field-team/field-daq/wiki/Fixed-Probe-Manual#operation)
  - [Output](https://github.com/g2-field-team/field-daq/wiki/Fixed-Probe-Manual#output)

# Hardware

# Fixed Probe Front-End

## Operations

This works for the absolute calibration fixed probes as well.  Just replace `fixed_probes` with `abs_fixed_probes`.

- automatic
    - edit the EXPT_FE array varialbe in the file `common/.expt-env`
    - then any of the scripts in `online/bin` will launch the front-end in a screen
- manual
    - launch from the command line with `fixed_probes -e g2-field`
    - launch from the midas control webpage by going to programs and using start


# Config

All the configuration is contained within the ODB.

## `Equipment/Fixed Probes/Settings`

- devices - links to WFD configurations for the front-end
- trg_seq_file - links to the defined sequence of NMR probes
- mux_conf_file - links to the multiplexer configuration
- fid_conf_file - links to the parameters used for online FID analysis
- max_event_time - the timeout to get an event from all WFDs
- mux_switch_time - the wait time after changing the DIO pins before triggering probes
- analyze_fids_online - self-explanatory
- use_fast_fids_class - flag to only use zero crossing online
- logfile - names front-end logfile dumped into "Logger/Log dir"
- event_rate_limit - maximum readout rate in Hz (shouldn't exceed 2 Hz)

## Other ODB

The front-end will readout periodically.  The rate can be adjusted with the key `/Equipment/Fixed Probes/Common/Period` which is represented in milliseconds.  The only other key that might be relevant is `/Experiment/Run Parameters/write_root` which turns on/off direct ROOT file output.


# Output

The standard output from this front-end is a MIDAS bank defined in [field-core](https://github.com/g2-field-team/field-core/blob/master/include/field_structs.hh).  If the write_root flag is true, then the front-end will also produce a local ROOT file with the data structure directly written out.  The tree can be attached with just a few lines of c code.

```c++
TFile *pf = TFile('resources/root/fixed_run_%05i.root');
TTree *pt = (TTree *)pf->Get("t_fxpr"); // 4 letter bank name is suffix

g2field::fixed_t data;
pt->SetBranchAddress("fixed", &data.sys_clock[0]);
pt->GetEntry(0); // Set data to the first entry.
```
