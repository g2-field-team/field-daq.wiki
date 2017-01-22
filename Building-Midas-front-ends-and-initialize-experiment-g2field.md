Before doing anything on this page, make sure the field-daq repository is on `develop` branch and up-to-date. Also make sure the install script in field-daq/common/scripts runs through without errors. In other words, all dependencies are installed.

## Building Midas front-ends
### Install field-core
```
cd ~/Applications/field-daq/common/submodules/field-core
git checkout develop
sudo make install
```

### Build and install vme interface
```
cd /Applications/field-daq/common/submodules/field-hardware-lib
git checkout develop
cd vme-hardware
make
sudo make install
```
   
### Build and install trolley interface
```
cd /Applications/field-daq/common/submodules/field-hardware-lib
git checkout develop
cd trolley-interface
make
sudo make install
```
### Build front-ends
```
cd /Applications/field-daq/common/src/frontends
make
```

## Initialize experiment g2-field
### Run master script
```
cd /Applications/field-daq/scripts
./init-expt.sh
```
### Start mhttpd
From any directory, run
```
mhttpd --http 8080
```
Then open a browser and type ```http://localhost:8080``` to the address bar. The Midas status page will show up.