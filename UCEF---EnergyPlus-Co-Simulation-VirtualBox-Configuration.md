In VirtualBox settings, go to Network and choose Host-only Adapter   

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/VboxNetworkSettingsHostOnly.jpg)

If the virtual machine is already powered on, go to Devices -> Network -> Network Settings...   

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/VirtualBox_Network_Settings_InVbox.jpg)

Note: with Host-only Adapter the virtual machine cannot access the rest of the internet, so if the simulation depends on web data access, it will not work with this method.

In virtual machine terminal, run `ifconfig`    
The correct IP is always 192.168.56.101 (even on a different computer!)   

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/VirtualBox_HostOnly_Ifconfig.png)

Change the IP in Joe_ep_fmu and config.txt to 192.168.56.101

### Preconfigured Shortcut
The IP for VirtualBox Host-only Adapter is preconfigured in:

UCEF Optimization [config.txt from here](https://github.com/SCU-Smart-Grid-CPS/TwoFedEPOpt/blob/brianupdates/EnergyPlusOpt2Fed/EnergyPlusOpt2Fed_deployment/config.txt)

The [Joe_ep_fmu from here](https://github.com/SCU-Smart-Grid-CPS/Energy-Plus-Co-Sim-Models/tree/main/Joe_ep_fmu_For_VirtualBox_Host-only_Adapter)