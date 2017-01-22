# Development Environment
I recommend using SLF6 as your development environment.  That way you can be sure everything will run fine on the final DAQ machines. You can set this up as a virtual machine ([Virtual Box](https://www.virtualbox.org/wiki/Downloads) + [SLF6.iso](https://fermilinux.fnal.gov/)). Follow [this wiki page](https://github.com/g2-field-team/field-daq/wiki/Detailed-Guides:-virtual-machine,-cvmfs-and-ups) for setting up SLF6.8 on a virtual machine.

Let me know if you have any issues and I can try to help.  

# Clone the field-daq repository
Just a few commands gets you there.

```bash
mkdir ~/Applications && cd ~/Applications
git clone --recursive https://github.com/g2-field-team/field-daq.git
cd field-daq
git checkout develop
```

# Before Installation

## Add yourself as a sudoer

In the field-daq repository, installation scripts are written for the core components needed to install ROOT/MIDAS/ROME and compile the example front-end.  Make sure you clone the repo first, and then you'll need to add yourself to the sudoers list.

Follow instructions on the [virtual machine setup guide](https://github.com/g2-field-team/field-daq/wiki/Detailed-Guides:-virtual-machine,-cvmfs-and-ups), item 11.

OR

Add yourself as a sudoer like this: `su root`, `visudo` (yes it's vi), toward the bottom underneath a commented out "%wheel   ALL(ALL)  ALL" add the same line but sub the first part for your username.  You'll also want to find the Defaults section and add `Defaults env_keep += "HOME", so that we install to the Packages directory.  Then to save and exit in vi press: ESC, :wq, ENTER.  Now you can install the dependencies.

## Set up kerberos
You need to config kerberos with the FNAL krb5.conf file.  The following script should set the configuration, then you need to run kinit <fnal-user>@FNAL.GOV.

```bash
cd ~/Applications/field-daq/common/scripts
sudo ./get-fnal-krb5conf.conf
```

# Dependency Installation

The setup should be ready for installation scripts.  Make sure you have an active kerberos ticket. Ideally, then sit back and grab some popcorn, but the current version still needs your attendance. PLEASE keep an eye on the terminal and type sudo passwords if needed, or select y/N. There are only a few things needs compiling from source, so it will not take that long. 

REMEMBER: run kinit <fnal-user>@FNAL.GOV.

```bash
cd ~/Applications/field-daq/common/scripts
./install.sh
```

The main script executes all installation scripts in the install.d subdirectory.  These perform the following:
- 00:Added external yum repos
- 10:Install yum dependencies, and configure python environment
- 20:Configure cvmfs and usp. gm2, root, boost, zmq, and also gcc, git implicitly are going to be handled by ups.
- 25:Update .bashrc
- 40:Install galil (trolley motion control)
- 45:Install Midas/MSCB/ROME
- 50:Install fid library
- 60:Install mbg tools

After install.sh finishes, you still need to do one thing manually: configure cvmfs auto mount. 
```
sudo vim /etc/auto.master
```
Add one line ```/cvmfs /etc/auto.cvmfs``` before ```+auto.master```. Then run
```
sudo service autofs restart
```

A few notes, for those that need to add similar scripts.  I've prefaced the scripts with two digits, 00-99, where #0 are executed with sudo and #5 are not.  The scripts are executed in number order and multiple scripts can have the same number as long as the don't depend on each other somehow.  The scripts that need sudo are the ones installing things system wide into /usr/local. I've gone with the convention of downloading git repos to ~/Packages so you don't need to be root user to compile them. We used to download to /usr/local/opt, but at Fermilab our DAQ machines does not allow us to use sudo -E to preserve environment. For now let's stick with ~/Packages. 

In the future much of this might be taken care of with spack, but the computing team are in a possible transition period where they may go from ups to spack or some other package manager, so I think until the dust settles on that decision we should work without dependence on that.

If you have any questions about adding/writing dependency install scripts email us, mwsmith2@uw.edu and rhong@anl.gov.