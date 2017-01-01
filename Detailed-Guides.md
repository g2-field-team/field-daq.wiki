- [Install VirtualBox](#virtualbox)
- [Install CernVM-FS](#cernvm-fs)
- [Setup UPS](#ups)

# VirtualBox
1: Download and install VirtualBox 5.1.4 on your computer
<https://www.virtualbox.org/wiki/Downloads>
Choose the install package for your host system (Not VM!!), and follow the guide to install

2: Download SL6.7-Fermi  (64bit desktop) from
<http://linux1.fnal.gov/download/slf6.7/>
Choose “install.DVD.x86_64/”, and the .iso disk image will be downloaded. Wait until the .iso file is downloaded. It may take a while since it is big.

## Create new virtual machine

3: Open VirtualBox (VB), click “New” to create a new virtual machine. Choose any name you want, Type should be “Linux”, Version should be “Red Hat (64-bit)”. (My example is based on Mac OS. Windows users may see a different menu layout, but the key settings are the same.)

4: For the next few steps, VB will ask you how much memory (at least 3GB) and disk space you want to allocate to your VM. Choose appropriate ones according to your own computer. For the “Hard disk”, choose “create a virtual hard disk now”, and choose “VDI” as the hard disk file type. For “Storage on physical hard disk”, choose “Dynamically allocated”. I suggest you choose at least 15GB for the VM.

5:After configuring the virtual machine, your newly created virtual machine will show up in the left list in VB. Click on the VM you created, and click “Start”. Then the virtual machine will boot. Because you haven’t installed the real operating system yet, it will ask you to choose the start-up disk (install media). Choose the SL6 image you downloaded, and then “start”. 

6: Then in the VM window, it will be just like you put the install disk to a real computer. Follow the instructions of installing SL6. When you click on the VM window, the mouse will be captured into the VM and not be able to move out automatically. To return your mouse to your host, click the Host button (VB will tell you what it is the first time when the VM captures your mouse).
Some key selections
* Choose “Install or upgrade an existing system”
* You can skip the media test
* Agree to discard existing data (since you don’t’ have any yet)
* Hostname: anyname you like, e.g. “gm2develop”
* Choose your root password and remember it for the rest of your life
* For “Which type of installation would you like?” page, you can simply choose “Use All Space”, or “Create Custom Layout” if you are an expert in playing with partitions.
* For Boot loader position, just use the default setting.
* Choose “Fermi Generic Desktop”, no additional options are needed
After all the selections, wait until the installation is done, and “reboot”

7: This is the first time you boot the VM, it will ask you to create users. Kdump is not essential. It may tell you “Not enough memory” if you didn’t allocate enough memory for the VM. Then it will be at the login screen. Use your username and password to login.

## Configure the new virtual machine

8: If you didn’t change any network settings in VB for your virtual machine, it should use NAT as the adapter type. In Scientific Linux, network is by default OFF. You need to click the network icon in the upper panel, and select “System eth0”. Then the VM  is connected to the internet if your host system is connected to internet through either LAN and Wifi. To make it auto connect, right click the network icon, edit connection, choose “system eth0”, edit, check the “connect automatically” box.

9: DO NOT UPDATE YOUR SYSTEM

Running software update will upgrade your system to Fermi SL6.8, and this will make the openssl-devel, which mysql-devel depends on, "non-installable". You are free to run the system software update after mysql-devel is installed (after you set up the development environment for the first time). If you REALLY want to update some of the packages at this moment, remember to uncheck the following two packages when they are available. I suggest (not require) you uncheck them even after mysql-devel is installed.

     Scientific Linux Fermi release files (slf-release-6.8-2)
     Release Notes for Scientific Linux Fermi 6.8 

10: (Optional) install the virtual box guest additions (an iso file)
<http://download.virtualbox.org/virtualbox/5.1.4/>
It will allow you to use mouse integration, share folder to your host, and etc. Just download the iso file, mount it to your system. A dialog window will pop up asking you whether to install automatically. Choose yes and proceed. You can also decline the auto install, and then go to the folder to run the run file.

After installing the guest additions, you can also activate options in the Virtual Box like bidirectional copy/paste, shared folder, etc. Find these options in "Settings" for your VM.

11: Add yourself as a sudoer
* Use root user (in terminal):

     ```su root```

* Edit file ```/etc/sudoers```

     ```vim /etc/sudoers```

* Uncomment line 105. After this, it will look like

     ```%wheel	ALL=(ALL)		ALL```

* Exit the su mode
* Through GUI, go to System->Administration->Users and Groups. Double click your user line, and a dialog window will pop up.  Choose “Groups” tab, check the “wheel” box, click “OK”
* Log out and log in.
* In terminal, try ```sudo bash``` to see if you can access root.

12: Configure ssh server

* install sshd (the ssh server) 

```sudo yum install openssh-server```

* Change your ```/etc/ssh/sshd_config```

     -Comment all Kerberos lines

     -Change PasswordAuthentication to yes

     -You can configure it in otherways if you know what you are doing. It can be configured that computer who has a key do not need password to connect

* Change your ```/etc/hosts.allow```, Uncomment the line
```sshd: ALL```

* run ```sudo service sshd restart```

# CernVM-FS
1: Making a directory for mounting

   `sudo mkdir -p /cvmfs/gm2.opensciencegrid.org`

2: Following these instructions to install CVMFS

* Install EPEL

    `sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm`

* Install the Yum priorities package

    `sudo yum install yum-plugin-priorities`
* Install OSG Repositories

     `sudo rpm -Uvh https://repo.grid.iu.edu/osg/3.3/osg-3.3-el6-release-latest.rpm`
* Install CVMFS

    `sudo yum install osg-oasis`
* Configure Fuse: Create or edit /etc/fuse.conf. It should contain a line:

    `user_allow_other`
* Configure CVMFS: 

Create or edit `/etc/cvmfs/default.local`. Its contents should be

     #Pull repositories that are in /cvmfs/*.* 
     CVMFS_REPOSITORIES="gm2.opensciencegrid.org"  
     # Talk directly to the stratum 1 server unless overriden in domain.d files 
     CVMFS_HTTP_PROXY=DIRECT 
     # Expand quota (units in MB) 
     CVMFS_QUOTA_LIMIT=20000 

Backup existing file(s) in '''/etc/cvmfs/config.d''' and delete them

Add gm2.opensciencegrid.org.conf to '''etc/cvmfs/config.d''', it should contain

    CVMFS_SERVER_URL="http://cvmfs-s1bnl.opensciencegrid.org:8000/cvmfs/@fqrn@;http://cvmfs-s1fnal.opensciencegrid.org:8000/cvmfs/@fqrn@;http://cvmfs-s1goc.opensciencegrid.org:8000/cvmfs/@fqrn@"

* Mount the CVMFS for gm2

    `sudo mount -t cvmfs gm2.opensciencegrid.org /cvmfs/gm2.opensciencegrid.org`

You can also make a script for this command for future use.

3: For more information, checkout

https://cdcvs.fnal.gov/redmine/projects/g-2/wiki/CVMFS

https://twiki.grid.iu.edu/bin/view/Documentation/Release3/InstallCvmfs

4: After mounting the gm2 CVMFS, the directory `/cvmfs/gm2.opensciencegrid.org` should contain

    README  log  prod  prod7

5: Automatic mounting cvmf. Edit `/etc/auto.master`, and add a line

     /cvmfs /etc/auto.cvmfs

before `+auto.master`. Then run `service autofs restart` to make the change take effect. At this point, the gm2 cvmfs is mounted to `/cvmfs/gm2.opensciencegrid.org`, but the `/cvmfs` directory seems empty if you run `ls`. This does not matter, you can get access to all the contents of `/cvmfs/gm2.opensciencegrid.org` like sourcing a script inside it. To view the directory using `ls`, simply run the full command `ls -l /cvmfs/gm2.opensciencegrid.org` and from then on this directory will be shown properly.

# UPS
### Before you start
Make sure your cvmfs installation and mounting is good. Check if `/cvmfs/gm2.opensciencegrid.org/` is empty.

### Initialize UPS for gm2
Source script everytime you open a new terminal window

`. /cvmfs/gm2.opensciencegrid.org/prod7/g-2/setup`

### Syntax of using `setup`

`setup ProductName version -q qualifier`

version format: `vxx_xx_xx`

qualifier example: `e7:prof` , `e8:debug`

### Use ups to setup environment for running gm2 (v7)

`setup gm2 v7_02_00 -q prof`

### Use ups to setup environment for root (v6.06.04b)

`setup root v6_06_04b -q e10:prof`

### Use UPS to setup environment for boost libary (v1.61.0)

`setup boost v1_61_0 -q e10:prof`

### Use UPS to setup environment for zmq libary (v4.1.5)

`setup zmq v4_1_5 -q e10:prof`

### Modify .bashrc 

Make sure the cvmfs is AUTOMOUNTED. To make the steps above done each time you open a new terminal, add the following lines to ~/.bashrc  

    . /cvmfs/gm2.opensciencegrid.org/prod7/g-2/setup
    setup gm2 v7_02_00 -q prof
    setup root v6_06_04b -q e10:prof
    setup boost v1_61_0 -q e10:prof
    setup zmp v4_1_5 -q e10:prof

WARNING: When you first open a terminal window after booting the system (or re-running automount) this will make your initialization of a new terminal window significantly slower! The second time will be much faster. Therefore, you may consider putting these lines in a separate shell script and source it every time you need it.
