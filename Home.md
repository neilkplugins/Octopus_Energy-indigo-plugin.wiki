# **Welcome to the Octopus Energy Indigo Plugin wiki!**

## Note: Some states (yesterday) not yet in the plugin store version, new version before this weekend but pre-release versions will support all states

## The Plugin Configuration Dialog

![Config Dialog](https://user-images.githubusercontent.com/12731595/81107495-34b85b00-8f0f-11ea-9db8-11cc71f709e6.png)

### CSV File Creation

If you wish to create daily CSV files, then enter the path to store them here. _(From version 0.1.3)_ If a device has the "create CSV files" option checked and the path has not been set at the Plugin Configuration then it will automatically default to and create a sub folder in the Indigo Plugin Preferences folder ("com.barn.indigoplugin.OctopusEnergy") and the plugin config will be updated automatically.

The CSV will include the "From Time" for the 30 mins that the rate is valid, then the rate including VAT

Files will be created with the current date, device name and "Rate" for rate devices.  Future versions will create "Gas" and "Consumption" files. Each device is configurable to create a CSV in the device config.

### Other Config Options

The current cap of 35p per kWh is set as the default, and could be updated by Octopus at some point.  
The Polling frequency can be reduced if it is critical that the device updates as close as possible to the change in rate (00m and 30m every hour), at the default the longest possible delay is one minute _(Reduced to 30s from version 0.1.3)_.  Lower values will have a minimal impact as the rates are only queried with an external call if an update is required.  The timeout should also not be required (I have seen one time out error, but will keep monitoring), and Debugging will add additional debug logging.


At present the checkbox for the API Key is not implemented, and will ask for your Octopus account email and API key which can be found on the Account Page when you create an Octopus Energy Account.  

## Creating an Octopus Energy Device - Electricity Tariff

![Energy Tariff Device Config](https://user-images.githubusercontent.com/12731595/81171465-57408780-8f94-11ea-97f8-d4fdfb5e3153.png)

And all you need to supply is your Postcode, with or without spaces.  The Postcode is used to retrieve your grid supply point(GSP).  I don't validate the postcode, but the dialog won't save unless it can retrieve an associated GSP.  This will then be used when you create a device, and you can have multiple devices with multiple postcodes (you may not have a house that is in two supply areas, but maybe you want to trigger for a second home).

You also have a check box to enable creation of a daily csv file per device, which will be saved to the path defined in the plugin config.

## The device itself

![Device Details](https://user-images.githubusercontent.com/12731595/81170915-68d55f80-8f93-11ea-9ae7-f12fa7415c97.png)


The main device UI State shows the current kWh rate, with the Postcode that it applies to.  (The eagle eyed will realise I do not live at Lands End or John O'Groats, but it is good to know what the I could be paying for Energy).

The plugin reports the min, max and average rates for the current day, and should respect British Summer Time (BST) if daylight savings applies. (Note this has not been tested through a change in Daylight Savings)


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

## Creating Triggers

![Create Trigger Dialogue](https://user-images.githubusercontent.com/12731595/81107872-be682880-8f0f-11ea-9716-0022b18ba514.png)


You can create triggers using the standard Indigo features for any of the device states.

## Actions

![Action config](https://user-images.githubusercontent.com/12731595/81452889-01303780-9180-11ea-9e6f-c873fdb66473.png)

Will create a CSV file named as follows containing the period and applicable rates

2020-05-08-_device_name_-Today-Rates.csv for todays rates and
2020-05-08-_device_name_-Action-Yesterday-Rates.csv

Either in the directory specified in the plugin config, or in the /Indigo 7.x/preferences/plugin/com.barn.indigoplugin.OctopusEnergy directory that it will create automatically if it does not exist.


