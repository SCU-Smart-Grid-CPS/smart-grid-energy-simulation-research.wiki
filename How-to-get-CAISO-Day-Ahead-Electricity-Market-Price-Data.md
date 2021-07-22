Version 0.9 - Stable, basic functionality
Brian Woo-Shem
Last updated: 2021-07-21
-----------------------------------------------------------------------------------------------------------------
CAISO Day Ahead Market rates determine pricing in the optimization simulation. Simulation program requires data for every 5 minute timestep for the entire simulation in one long column, but the main data source only gives us a graph one day at a time. This process can quickly obtain and convert the data format.

Use this link format, but change the month, day, and year as indicated. For single digit days, use 01, 02,...

www.caiso.com/Documents/Day-AheadDailyMarketWatchMMMDD-YYYY.html


On the first graph, hover over so the PGAE line is selected. Notice that it provides the price by hour in the pop up box.

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_1.PNG)

Right click while still selecting this line, and click Inspect

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_2_rtclick_inspect.PNG)

In the Inspector Console window, go to the Sources tab and click Day-AheadDailyMarketWatch… on the left panel. 

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_3_dayahead.PNG)

Scroll to line 447, it should say var lmp_pgae_ifm and then an array

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_4_dataArray.PNG)

Copy this line into a text file.
Double check that the numbers match the PGAE line on the first graph.

Repeat for as many days as needed. Once complete, the text file will look like this:

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_5_txt-raw.PNG)

Remove all of the var lmp_pgae_ifm = [ and ], text. Get all the numbers separated by commas only. Use find and replace for more than a few days.

Should now look like this:

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_5_txt-proc.PNG)

Save the file as a .csv

Use the hourlyTo5min.py code to convert it to 5 minute data in columns needed by UCEF. Result looks like this: 

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/caiso_day_ahead_7_result.PNG)