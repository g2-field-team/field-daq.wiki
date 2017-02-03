## Prerequisite
* Midas installation
* cvmfs/ups configured
* field-core installed

## Start a new developing directory
In directory ```~/Applications/field-daq/common/src/art```, there is a script ```gm2Dev.sh``` for setting up the gm2 analysis developing area. Copy this script to the home directory and source it. Remember to source is every time you open a new terminal for analysis development. (We didn't add this to .bashrc because we may not want to do analysis development each time openning a terminal window.)
```
cd ~
cp ~/Applications/field-daq/common/src/art/gm2Dev.sh ~/
. gm2Dev.sh
```
## Getting the source code
There are 7 repositories to clone using ```mrb g``` command. Navigate to the MRB source directory first.
```
cd $MRB_SOURCE
mrb g -b feature/tier0v7-field gm2dataproducts
mrb g -b feature/tier0v7-field gm2unpackers
mrb g -b feature/tier0v7-field gm2dqm
mrb g -b feature/tier0v7-field gm2midastoart
mrb g -b develop gm2util
mrb g -b develop gm2geom
mrb g -b develop gm2field
```
## Build the source code
After cloning the repositories above, build the Art modules.
```
mrb uc
. mrb s
mrb b --generator ninja
```
The building procedure will take some time depending on the power of your machine. The more cores there are, the faster the building is. However, more cores will use more memory. Make sure you allocate enough memory to the VM. If running on a real machine, make sure the memory is enough (8G or more is recommended).

## Try examples
Try examples in ```gm2field/example```. To run an Art job
```
gm2 -c filename.fcl
```