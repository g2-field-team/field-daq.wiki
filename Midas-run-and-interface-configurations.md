## Sub-run scheme set up
1: Go to ODB directory /Logger/Channels/x/Settings

2: Set the key "Subrun Byte Limit" to the number of byte you want in each suborn data. For us, 2GB should be a good number, so put in 2000000000.

3: Set the key "Filename" to "YourFileName%05d_%02d.mid". (The meaning of  %05d and %02d are the same as those in c strings, and they are Run#_SubRun#) 

More Info: <https://midas.triumf.ca/MidasWiki/index.php/Keys_in_the_ODB_/Logger/Channels_subtree#Subrun_Byte_limit>,

<https://midas.triumf.ca/MidasWiki/index.php/Subruns>

## Program page setting
This page shows the status of the programs related to midas, like mhttpd, mlogger, front-ends and other clients. It is good to keep the tabs of front-ends and start/stop them conveniently there. To keep the a tab persistent after it stops, we need to edit the odb tree "/Programs/Program_Name", and set the key "/Programs/Program_Name/Required" to "y". Also add the command to start the program to the key "/Programs/Program_Name/Start command". When we click the "Start" button on the Program page for that program, this "Start command" will be executed. 

Tip: It is better to add the bin directory of front-ends to environment variable PATH.

Warning: If the odb key "/Experiment/Prevent start on required program" is set to "y", then runs won't start until all programs with "/Programs/Program_Name/Required" set to "y" are ON.

More info: <https://midas.triumf.ca/MidasWiki/index.php//Programs_ODB_tree>,

<https://midas.triumf.ca/MidasWiki/index.php/Programs_Page>