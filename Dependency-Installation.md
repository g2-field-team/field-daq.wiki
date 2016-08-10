# Dependency Installation (Under Development)

## Development Environment
I recommend using SLF6 as your development environment.  That way you can be sure everything will run fine on the final DAQ machines. You can set this up as a virtual machine ([Virtual Box](https://www.virtualbox.org/wiki/Downloads) + [SLF6.iso](https://fermilinux.fnal.gov/)).  Let me know if you have any issues and I can try to help.  One caveat, I had trouble getting the guest additions to work with this distro, [this page](http://www.jianshu.com/p/863bea519106) was very helpful in resolving these issues.

## Clone the field-daq repository
Just a few commands gets you there.

```bash
mkdir ~/Applications && cd ~/Applications
git clone --recursive https://github.com/g2-field-team/field-daq.git
git checkout develop
```

## Dependency Installation
In the field-daq repository, I wrote installation scripts for the core components needed to install ROOT/MIDAS/ROME and compile the example front-end.  Make sure you clone the repo first, and then you'll need to add yourself to the sudoers list.  Add yourself as a sudoer like this: `su root`, `visudo` (yes it's vi), toward the bottom underneath a commented out "%wheel   ALL(ALL)  ALL" add the same line but sub the first part for your username.  You'll also want to find the Defaults section and add `Defaults env_keep += "HOME", so that we install to the Packages directory.  Then to save and exit in vi press: ESC, :wq, ENTER.  Now you can install the dependencies.

```bash
cd ~/Applications/field-daq/common/scripts
sudo ./install.sh
```

The main script executes all installation scripts in the install.d subdirectory.  These perform the following:
- Added external yum repos
- Install yum dependencies
- Download and install ROOT from source
- Download and install MIDAS/ROME

Note: you need an active kerberos ticket to access the gm2midas repository that contains MIDAS/ROME.
Also note: this may take a while since we are compiling ROOT and boost from scratch.
