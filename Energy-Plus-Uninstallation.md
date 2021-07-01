Unfortunately, there were tons of tutorials on INstalling, but nothing at all on UNinstalling Energy Plus, so I decided to change that.

# Windows
1. Go to the directory where Energy Plus is installed, typically _This PC \ Local Disk (C:) \ EnergyPlusV9-#-#_. 
2. Look for _maintenancetool.exe_ and run it. 
3. Under the window that pops up, select "Remove all components" and follow the various prompts.

See screenshot below for example:   
![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/Uninstall_EP_Windows.png)

Note: This method was tested with Energy Plus 9-5-0 on Windows 10. It should work for EP 8-0-0 and newer on Windows 7 and newer.

# Linux
1. In the Terminal, go to the directory where Energy Plus is installed. This can vary between distributions. On Ubuntu 20: _/usr/local/EnergyPlus-9-#-#_. Note: for those not familiar with the Linux command line, in most recent distributions right click in the file manager has an option to open in Terminal.
2. Run `bash uninstall.sh`
3. Approve any prompts that appear, then wait for it to complete.

Example:   
![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/Uninstall_EP_Linux.png)

Note: This method was tested with Energy Plus 9-5-0 on Ubuntu 20. It should work for EP 8-0-0 and newer on most modern Linux distributions.