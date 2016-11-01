## Sub-run scheme set up
1: Go to ODB directory /Logger/Channels/x/Settings

2: Set the key "Subrun Byte Limit" to the number of byte you want in each suborn data. For us, 2GB should be a good number, so put in 2000000000.

3: Set the key "Filename" to "YourFileName%05d_%02d.mid". (The meaning of  %05d and %02d are the same as those in c strings, and they are Run#_SubRun#) 