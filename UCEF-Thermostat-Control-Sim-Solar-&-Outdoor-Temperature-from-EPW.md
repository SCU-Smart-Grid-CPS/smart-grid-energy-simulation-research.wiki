Obtaining the 5-minute data needed to run the home energy thermostat control simulations to match the Energy Plus weather files.

## Prerequisites
1. EPW weather file (.epw)
2. Working stand-alone simulation .idf for that location

## Set Dates
Go to Run Period. Set the dates for the starting day of the simulation to one day AFTER the simulation should end. This is because the UCEF optimizers need to get data for a few hours ahead of time, so stopping at the same time the simulation stops will cause data not found problems in the Python.

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/EP_5minWeather_RunPeriod.png)

## Ensure correct outputs
Go to Output:Variable. Set _Site Outdoor Air Drybulb Temperature_ and _Site Direct Solar Radiation Rate per Area_ with frequency of timestep as shown. Leave other variables as-is.

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/EP_5minWeather_outputvariable.png)

## Post Processing
1. Find & open the csv with the same name as the idf file. 
2. Delete the design days (1-7 days at the top that are not on the run period)
3. Delete all but the columns for _Site Outdoor Air Drybulb Temperature_ and _Site Direct Solar Radiation Rate per Area_. Keep the single row of header. Save and name this sheet based on run period and location.
4. Copy the sheet to Solar.xlsx and delete the temperature column. 
5. Copy to OutdoorTemp.xlsx and delete the radiation column

The result should look something like this:

![](https://github.com/SCU-Smart-Grid-CPS/smart-grid-energy-simulation-research/blob/Tutorials/screenshots/EP_5minWeather_xslx_files.png)


