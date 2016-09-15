1: Download and install VirtualBox 5.1.4 on your computer
<https://www.virtualbox.org/wiki/Downloads>
Choose the install package for your host system (Not VM!!), and follow the guide to install

2: Download SL6.7-Fermi  (64bit desktop) from
<http://linux1.fnal.gov/download/slf6.7/>
Choose “install.DVD.x86_64/”, and the .iso disk image will be downloaded. Wait until the .iso file is downloaded. It may take a while since it is big.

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
