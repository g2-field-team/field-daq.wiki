# Hardware
## Bartington Mag690 magnetometer
<http://www.bartington.com/presentation/mag690-low-cost-three-axis-magnetic-field-sensor>
## Power supply/conditioning unit (PS/CU)
## National Instruments PCIe-6259 ADC
<http://sine.ni.com/nips/cds/view/p/lang/en/nid/201814>

# Software
## Dependencies
### NI DAQmx Base 15.0
<http://www.ni.com/download/ni-daqmx-base-15.0/5644/en/>  

Installation:  
Run the following set of commands to download and install DAQmx Base 15.0. Note: You will have to scroll and accept two license agreements.  

    cd ~/Downloads
    wget http://ftp.ni.com/support/softlib/multifunction_daq/nidaqmxbase/15.0/linux/nidaqmxbase-15.0.0.iso
    sudo mkdir /mnt/iso
    sudo mount -t iso9660 -o loop ~/Downloads/nidaqmxbase-15.0.0.iso /mnt/iso/
    cd /mtn/iso/nivisa
    sudo ./INSTALL
    cd ..
    sudo ./INSTALL

Files are installed at /usr/local/natinst.  
C header is  

    #include <NIDAQmxBase.h>

Makefile lib is

    LIBS += -lnidaqmxbase

Support for NI DAQmxBase is at <http://zone.ni.com/reference/en-XX/help/370471AE-01/>.

## MIDAS frontend
### ODB
### DAQ parameters

# DQM
## Errors, alarms, and alerts

# Analysis
*Future update.*