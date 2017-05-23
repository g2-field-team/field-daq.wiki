# Hardware
## Bartington Mag690 magnetometer
<http://www.bartington.com/presentation/mag690-low-cost-three-axis-magnetic-field-sensor>
## Power supply/conditioning unit (PS/CU)
With the power entry header on the left side, the connections on the headers (read in the standard left-right, top-bottom way) are: 
***
**Power entry header:**  
1. +12 V  
2. -12 V  
3. PWR GND
***
**Fluxgate input header:**  
1. +12 V  
2. X1 in  
3. +12 V  
4. Y1 in  
5. -12 V  
6. Z1 in  
7. -12 V  
8. X2 in  
9. PWR GND  
10. Y2 in  
11. PWR GND  
12. Z2 in  
13. SIG GND 1  
14. SIG GND 2 
*** 
**Output header:**  
1. Y1 DC out  
2. Y1 AC out  
3. Z1 DC out  
4. X1 AC out  
5. Z1 AC out  
6. X1 DC out  
7. X2 AC out  
8. SIG GND 1  
9. X2 DC out  
10. SIG GND 2  
11. Y2 DC out  
12. Z2 DC out  
13. Y2 AC out  
14. Z2 AC out 
***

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


## Includes
### *field-daq/common/src/frontends/include/fluxgate_utils.hh*
Defines internal ("hidden") parameters, and (for the time being) the fluxgate data struct.

## MIDAS frontend
### [ODB](https://github.com/g2-field-team/field-daq/wiki/Fluxgate-ODB-structure)
### DAQ parameters

# DQM
## Errors, alarms, and alerts

# Analysis
*Future update.*