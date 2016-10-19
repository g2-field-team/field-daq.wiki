Collect strange/common problems which occur here.

## Virtualbox
- **Can't get kerberos ticket** 
  - Problem: Often the clock on the virtual machine loses sync with the host machine
  - Solution: run `sudo service ntpd restart` twice, that should re-synchronize the system clock
- **Display never reaches login page after reboot**
  - Problem: I've had this happen after updates apparently break the X11 config file
  - Solution: A little trickier
    - Interrupt the bootloader with a few 'esc'
    - Press 'e' on the current kernel version (probably top)
    - Press 'e' again on line with 'kernel'
    - Add a space then a '3' at the end of the initial text
    - Press 'b' to boot
    - It should boot to a terminal where you can use `sudo rm /etc/X11/xorg.conf`
    - Now rebooting normally should bring up the login page