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

## Before Installation

### Add yourself as a sudoer
In the field-daq repository, I wrote installation scripts for the core components needed to install ROOT/MIDAS/ROME and compile the example front-end.  Make sure you clone the repo first, and then you'll need to add yourself to the sudoers list.  Add yourself as a sudoer like this: `su root`, `visudo` (yes it's vi), toward the bottom underneath a commented out "%wheel   ALL(ALL)  ALL" add the same line but sub the first part for your username.  You'll also want to find the Defaults section and add `Defaults env_keep += "HOME", so that we install to the Packages directory.  Then to save and exit in vi press: ESC, :wq, ENTER.  Now you can install the dependencies.

### Set up kerberos
You need to copy the FNAL krb5.conf file.  The following command should set the configuration, then you need to run kinit <fnal-user>@FNAL.GOV.

```bash
sudo wget http://computing.fnal.gov/authentication/krb5conf/Linux/krb5.conf -O /etc/krb5.conf
```

## Dependency Installation

The setup should be ready for installation scripts.  Make sure you have an active kerberos ticket, then sit back and grab some popcorn.  We are compiling things from source, so this will probably take a bit.

```bash
cd ~/Applications/field-daq/common/scripts
./install.sh
```

The main script executes all installation scripts in the install.d subdirectory.  These perform the following:
- Added external yum repos
- Install yum dependencies
- Download and install ROOT from source
- Download and install MIDAS/ROME

