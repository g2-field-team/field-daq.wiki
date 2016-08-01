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
