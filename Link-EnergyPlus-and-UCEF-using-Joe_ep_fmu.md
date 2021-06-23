# Match the IP address
In the UCEF Linux VM

     ifconfig

In the output, usually choose the first entry under "inet". Avoid any that say "netmask" or "broadcast"

Change the following:
1. In Windows, go to Joe_ep_fmu folder and open _ipconfig.txt_. Change the IP to match, keeping the commas. 

       IP Address:  ,123.45.6.7.8, //Input the IP address here

2. In UCEF simName_generated, open _config.txt_ and change the line under `ip_address` 

Note: At least when using the cluster, it was not necessary to edit Joe_ep_fmu.dll, line 298

# File Paths
Socket federate needs to find _config.txt_. In the Socket.java, find all lines referencing a file path, and match the file path starting with _/home/username/.../simName_generated_ 

Controller may need to find the python script, this will be in _/home/username/.../simName_generated_ 

Avoid renaming files inside the deployment and generated folders. If you do, be sure to propagate that change to every code that may reference that filepath.

After making these changes, be sure to [rebuild](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/wiki/Build-&-Compile-UCEF-Simulations).

# Common Issues
## Simulation starts to run then the entire UCEF VM freezes, or the simulation starts fast then slows down significantly.
Most likely the UCEF VM does not have enough RAM and CPU power. For a single house, each Java process uses 130-180 MB and total usage at least 1.9 Gb of RAM.
Recommended minimum: RAM = 4096 MB and CPU = 2.

## One of the federates crashes, or Federation Manager says "WARN Federate [] has crashed."
"sending fake resignation because it was too rude to"

Go to _simName_deployment/logs_ and open the most recent log for each federate. Particularly pay attention to the federate that crashed.

### Error message includes `java.io.FileNotFoundException`
Go to the java file for that federate and check the filepaths. 

### One of the federates Error "federation doesn't exist: simName" 
Check the IP in _config.txt_

If you have not done it since powering on the VM, put in terminal

     sudo sysctl -p


## Make sure to close all previous XTerm windows before running!
