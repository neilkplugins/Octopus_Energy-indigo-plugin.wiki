# **Welcome to the Octopus Energy Indigo Plugin wiki!**


## The Plugin Configuration Dialog

![Config Dialog](https://user-images.githubusercontent.com/12731595/81107495-34b85b00-8f0f-11ea-9db8-11cc71f709e6.png)

### CSV File Creation

If you wish to create daily CSV files, then enter the path to store them here.  If a device has the "create CSV files" option checked and the path has not been set at the Plugin Configuration then it will automatically default to and create a sub folder in the Indigo Plugin Preferences folder ("com.barn.indigoplugin.OctopusEnergy") and the plugin config will be updated automatically.

The CSV will include the "From Time" for the 30 mins that the rate is valid, then the rate including VAT

Files will be created with the current date, device name and "Rate" for rate devices.  Future versions will create "Gas" and "Consumption" files. Each device is configurable to create a CSV in the device config.

### Other Config Options

The current cap of 35p per kWh is set as the default, and could be updated by Octopus at some point.  
The Polling frequency can be reduced if it is critical that the device updates as close as possible to the change in rate (00m and 30m every hour), at the default the longest possible delay is 30 seconds.  Lower values will have a minimal impact as the rates are only queried with an external call if an update is required.  The timeout should also not be required (I have seen one time out error, but will keep monitoring), and Debugging will add additional debug logging.



## Creating an Octopus Energy Device - Electricity Tariff

![Energy Tariff Device Config](https://user-images.githubusercontent.com/12731595/86282312-e5bd3800-bbd6-11ea-82d3-a08cdb1c033f.png)

You need to supply is your Postcode, with or without spaces.  The Postcode is used to retrieve your grid supply point(GSP).  I don't validate the postcode, but the dialog won't save unless it can retrieve an associated GSP.  This will then be used when you create a device, and you can have multiple devices with multiple postcodes (you may not have a house that is in two supply areas, but maybe you want to trigger for a second home).

You also have a check box to enable creation of a daily csv file per device, which will be saved to the path defined in the plugin config.

## Exporting directly to the MatplotLib Plugin to create a daily rates graph

The option "Publish to MatPlotLib Plugin CSV folder as agile_today.csv" will automatically create a file that can be consumed by the Matplotlib plugin in the correct format (the same format used by the CSV engine).  You will also need to enter the path you use for the other CSV files you use with the MatplotLib Plugin, the same folder you use for any CSV generation engines.  If the path is correct then the entry "agile_today" will appear in the data source pull down in the chart configuration.



## Creating Devices

The plugin uses two device types, the first that shows the current days rates, and the second that retrieves actual consumption from the Octopus API for either Gas and Electricity.  The plugin also stores the previous days tariff and calculates the actual cost based on the consumption you used (this is done by the plugin and not part of Octopus' API).

### Octopus Energy Electricity rates device

![Device Details](https://user-images.githubusercontent.com/12731595/81170915-68d55f80-8f93-11ea-9ae7-f12fa7415c97.png)


The main device UI State shows the current kWh rate, with the Postcode that it applies to.  

The plugin reports the min, max and average rates for the current day, and should respect British Summer Time (BST) if daylight savings applies. (Note this has not been tested through a change in Daylight Savings, and it is possible some inconsistencies may happen in the autumn but further investigation will happen in a future version that addresses consumption as the API has some inconsistencies in this regard that I now have documentation on)


### The device has the following states

_Current_Electricity_Rate_

The rate applicable to the current 30 minute charging period

_Daily_Average_Rate_ and _Yesterday_Average_Rate_

The mean of the 48 rates across the current (and previous) 24 hour period  

_Daily_Max_Rate_ and _Yesterday_Max_Rate_

The maximum rate in the current (and previous) 24 hour period

_Daily_Min_Rate_ and _Yesterday_Min_Rate_

The minimum rate in the current (and previous) 24 hour period

_Daily_Standing_Charge_ and _Yesterday_Standing_Charge_

The daily charge that you pay for the electricity supply (this can be higher than some other suppliers).  It is unlikely to change but does include Yesterdays figure for completeness

_Current_From_Period_

Is used to show which of the 48 periods of 30 minutes you are in, useful for logging but also used to check if an update is actually required

_API_Today_ and _API_Afternoon_Refresh_

This state is used to check if the daily stats need to be updated.  The Afternoon refresh currently forces an update at 17:00Z due to the timing of the rate updates from the API, and this state is used to track if the update has happened.  (The wholesale rates get published in CET late afternoon, the API returns using UTC).  The max, min and average for the day may/will change after the 17:00Z refresh due to the mismatch between the wholesale rates being published in CET for the full 24 hour period of either GMT or BST if daylight savings applies.  If you want to log/graph those figures then do so after 18:00 UK time and you will get consistent results.

_From-00-00 to From-23-30_

This is a series of 48 states that show the rate that will apply during that 30 mins (so From-00-00 covers 00:00 to 00:29:59) etc.  You can display these on a control page, and they are also used to map to the consumption data from the previous day.

_lowest_30m_cost & lowest_30m_time_

These two states provide the cost and time for the lowest cost period in the coming 24 hours (23 if the final hours rate is not published)

_lowest_1h_cost  & lowest_1h_time_ (And similar states for 2/3/4 hours)

This is similar to the lowest 30m rate, but it calculates the best start time to run a load  if that load runs for longer than 30 minutes, it essentially calculates the cheapest slot during the day to run an appliance that takes a certain time to run, and gives you the average rate for that slot.

### Octopus Energy Historical Consumption or Cost

![Consumption Device Config](https://user-images.githubusercontent.com/12731595/86285029-d4c2f580-bbdb-11ea-982d-8ba8696ecb32.png)

The consumption device does require you to have an Octopus API key, so to use this functionality you need to have completed your switch or already have an active account.

### Octopus Energy API Key & Meter Details

This is available at [https://octopus.energy/dashboard/developer/](https://octopus.energy/dashboard/developer/) as well as the relevant Electricity Meter MPAN, Gas Meter MPRN and the Meter Serial numbers.

### Meter Type

You need to choose between electricity and gas meter consumption data (presuming Octopus also supply your Gas and you have a smart gas meter)

### Calculate Electricity Cost

If you select this checkbox, instead of showing consumption in kWh, for electricity it will apply the tariffs from yesterday to calculate the actual cost. If you do this you may choose to create 2 electricity consumption devices, one with the box ticked to show costs, and one without to show kWh consumption.

### Do you want to log consumption data in a CSV file 

If you check this box, a daily CSV file will be created in the folder you specify in the plugin configuration


## Creating Triggers

![Create Trigger Dialogue](https://user-images.githubusercontent.com/12731595/81107872-be682880-8f0f-11ea-9716-0022b18ba514.png)


You can create triggers using the standard Indigo features for any of the device states.

## Actions

![Action config](https://user-images.githubusercontent.com/12731595/81452889-01303780-9180-11ea-9e6f-c873fdb66473.png)

Will create a CSV file named as follows containing the period and applicable rates

2020-05-08-_device_name_-Today-Rates.csv for todays rates and
2020-05-08-_device_name_-Action-Yesterday-Rates.csv

Either in the directory specified in the plugin config, or in the /Indigo 7.x/preferences/plugin/com.barn.indigoplugin.OctopusEnergy directory that it will create automatically if it does not exist.

## Plugin Menu Items (from the Plugin pull down)

![Menu Items List](https://user-images.githubusercontent.com/12731595/82142875-8f1eb900-9837-11ea-8e6d-ff481d828877.png)

_Write All Rate Information to the Event Log for All Devices_ dumps a copy of the stored half hourly rates for all devices to the event log for today and yesterday.  

_Write All Device Information to the Debug Log for All Devices (debug needs to be enabled)_ writes all device information to the debugLog (so plugin debugging needs to be enabled), should only be necessary to help diagnose issues

_Force and API refresh for all devices at next update cycle_ will make a fresh call to the Octopus API during the next refresh cycle (by default within the next 30s) which may be useful if API errors have resulted in an inconsistent device state.  Should not be required but if the failure mode was not caught, or if the API has been having issues it will also test connectivity. You can use this option if you find any inconsistency in the rate information, it has been known for example that the new rates are published late and it may be necessary to force a refresh.

