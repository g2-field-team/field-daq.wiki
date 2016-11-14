# Setup
After you've ensured that all your front-ends and analyzers compile, the scripts in `online/bin/` provide a simple way to get the experiment running.  You do need to copy and configure a file that is sourced by the scripts first though.

```
cp common/template/expt-env common/.expt-env
```
Then edit it to match the current experiment.

# Utilities
With the .expt-env file configured, the scripts in `online/bin` can be used to start and kill the experiment components.  There are separate scripts for front-ends, analyzers, and MIDAS utilities, but usually you'll just want to use the aggregated ones for the entire experiment.  A few of the nice things about setting things up this way is a uniform interface to run multiple experiments simultaneous and the ability to monitor program output at any time by attaching to the screen `screen -r <expt-name>.<program-name>`.

## Essentials
- start_daq.sh - launch all processes to run the experiment in separate screens
- kill_daq.sh - kill all screens running processes related to the current experiment
- restart_daq.sh - kills any experiment programs that are running and re-launches all programs