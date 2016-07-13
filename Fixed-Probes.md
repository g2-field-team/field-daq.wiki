# Fixed Probes

The Fixed Probe Front-End reads out FID signals from 378 fixed probes located around the storage ring.

## Specifications

### Data Rates
We hope to read out all the probes at a rate around the super cycle of the beam, 1.33 seconds.  We have the option to keep full waveforms at 10 MHz or sparse waveforms at 1 MHz as well full 10 ms waveforms or truncated 4 ms waveforms.  The truncated, sparse waveforms are the primary data structure, but we may want the option to keep full waveforms occasionally. There are is other data in the stream, for example timestamps, but the waveform account up 99% of the data size.

If we only took truncated, sparse waveforms, that would put our data rate for 16 bit waveforms at about 4 MB/s.  Over the life of the experiment, assuming 2 years at 100% uptime, we would accrue 250 TB of data.  It's probably not necessary to keep every waveform, but maybe 1 every minute or so is fine.  That cuts the total data down by about a factor of 45.  We could also keep the full 10 MHz waveform every 100 minutes or so, say 2 hours.  That would be our total output at around 6 TB which is completely reasonable.
