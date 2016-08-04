# Installation (Under Development)

## Development Environment
I recommend using SLF6 as your development environment.  That way you can be sure everything will run fine on the final DAQ machines. You can set this up as a virtual machine ([Virtual Box](https://www.virtualbox.org/wiki/Downloads) + [SLF6.iso](https://fermilinux.fnal.gov/)).  Let me know if you have any issues and I can try to help.  One caveat, I had trouble getting the guest additions to work on OS X, [this page](http://www.jianshu.com/p/863bea519106) was very helpful in resolving these issues.

## Clone the field-daq repository
Just a few commands gets you there.

```bash
mkdir ~/Applications && cd ~/Applications
git clone --recursive https://github.com/g2-field-team/field-daq.git
```

## Dependency Installation
In the field-daq repository, I wrote installation scripts for the core components needed to install ROOT/MIDAS/ROME and compile the example front-end.  After cloning the repo you can simply do:

```bash
cd ~/Applications/field-daq/common/scripts
./install.sh
```

The main script executes all installation scripts in the install.d subdirectory.  These perform the following:
- Added external yum repos
- Install yum dependencies
- Download and install ROOT from source
- Download and install MIDAS/ROME

Note: you need an active kerberos ticket to access the gm2midas repository that contains MIDAS/ROME.
Also note: this may take a while since we are compiling ROOT from scratch.
