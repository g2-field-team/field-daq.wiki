### Before you start
Make sure your cvmfs installation and mounting is good. Check if `/cvmfs/gm2.opensciencegrid.org/` is empty.

### Initialize UPS for gm2
Source script everytime you open a new terminal window

`. /cvmfs/gm2.opensciencegrid.org/prod/g-2/setup`

### Syntax of using `setup`

`setup ProductName version -q qualifier`

version format: `vxx_xx_xx`

qualifier example: `e7:prof` , `e8:debug`

### Use ups to setup environment for running gm2 (v6)

`setup gm2 v6_04_00 -q prof`

### Use ups to setup environment for root (v5.34.25)

`setup root v5_34_25 -q e7:prof`

### Use UPS to setup environment for boost libary (v1.57.0)

`setup boost v1_57_0 -q e7:prof`

### Modify .bashrc 

Make sure the cvmfs is AUTOMOUNTED. To make the steps above done each time you open a new terminal, add the following lines to ~/.bashrc  

    . /cvmfs/gm2.opensciencegrid.org/prod/g-2/setup
    setup gm2 v6_04_00 -q prof
    setup root v5_34_25 -q e7:prof
    setup boost v1_57_0 -q e7:prof

WARNING: When you first open a terminal window after booting the system (or re-running automount) this will make your initialization of a new terminal window significantly slower! The second time will be much faster. Therefore, you may consider putting these lines in a separate shell script and source it every time you need it.