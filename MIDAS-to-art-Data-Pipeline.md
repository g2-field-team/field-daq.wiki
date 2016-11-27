#**IN PROGRESS**

This guide assumes starting from the point where front-ends compile and a simulation experiment will run.  And CVMFS is setup and working fine.

# Setting up for Development

The first time you'll need to setup gm2 packages (later you can do this from the development directory).  The release version might not be up to date.

```
setup gm2 v7_02_00 -q prof
```

Then create a development workspace with `mrb newDev`.  Next, checkout the necessary gm2 art repos (make sure your kerberos ticket is active).ls


```
mrb g -b feature/tier0v7 gm2midastoart
mrb g -b feature/tier0v7 gm2dataproducts
mrb g -b art gm2dqm
```

Now you should try building the art modules.  To do this you need a few commands to update cmake files, source the mrb scripts, and build the modules.


```
mrb uc
. mrb s
mrb b
```

Caveat: You may need to copy a local product over to the development area.  I kept getting errors about not finding gm2midas, so I copied

```
cp -r /cvmfs/gm2.opensciencegrid.org/prod7/g-2/gm2midas localProducts_<flavor>/
```

Note: Everytime you go to do development work, you're going to need to source the setup script in <dev-dir>/local???/setup, then do a `. mrb s` to update your environment variables.  Try the three commands above often while troubleshooting.

# Adding field modules

There are a few steps in converting MIDAS events into art events

## MIDAS-to-art

This now works in a general way.  You just need to put your BANK name in the fcl file and 

Optional: comment out the event_id checking in `gm2midastoart/sources/MidasBankInput_sources.cc` (around line 250) 


