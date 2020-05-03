# **Welcome to the Octopus Energy Indigo Plugin wiki!**

## The Plugin Configuration Dialog

![Plugin Configuration](https://user-images.githubusercontent.com/12731595/80535958-84d87000-8999-11ea-9f2c-6c26b1259e15.png)

### CSV File Creation

If you wish to create daily CSV files, then enter the path to store them here. _(From version 0.1.3)_ If a device has the "create CSV files" option checked and the path has not been set at the Plugin Configuration then it will automatically default to and create a sub folder in the Indigo Plugin Preferences folder ("com.barn.indigoplugin.OctopusEnergy") and the plugin config will be updated automatically.

The CSV will include the "From Time" for the 30 mins that the rate is valid, then the rate including VAT

Files will be created with the current date, device name and "Rate" for rate devices.  Future versions will create "Gas" and "Consumption" files. Each device is configurable to create a CSV in the device config.

### Other Config Options

The current cap of 35p per kWh is set as the default, and could be updated by Octopus at some point.  
The Polling frequency can be reduced if it is critical that the device updates as close as possible to the change in rate (00m and 30m every hour), at the default the longest possible delay is one minute _(Reduced to 30s from version 0.1.3)_.  Lower values will have a minimal impact as the rates are only queried with an external call if an update is required.  The timeout should also not be required (I have seen one time out error, but will keep monitoring), and Debugging will add additional debug logging.


At present the checkbox for the API Key is not implemented, and will ask for your Octopus account email and API key which can be found on the Account Page when you create an Octopus Energy Account.  

## Creating an Octopus Energy Device - Electricity Tariff

And all you need to supply is your Postcode, with or without spaces.  The Postcode is used to retrieve your grid supply point(GSP).  I don't validate the postcode, but the dialog won't save unless it can retrieve an associated GSP.  This will then be used when you create a device, and you can have multiple devices with multiple postcodes (you may not have a house that is in two supply areas, but maybe you want to trigger for a second home).

You also have a check box to enable creation of a daily csv file per device, which will be saved to the path defined in the plugin config.

## The device itself

![Device Detail](https://user-images.githubusercontent.com/12731595/80410610-c6e2b280-88c2-11ea-8534-6fa688b25123.png)

The main device UI State shows the current kWh rate, with the Postcode that it applies to.  (The eagle eyed will realise I do not live at 10 Downing Street, but it is good to know what the PM could be paying for Energy).

## Plugin uses UTC not British Summer Time internally 

It should be noted the notion of a "day" in this plugin is always based on UTC, not British Summer Time (BST). It only impacts the "average" and the "max" and "min" will be based on the current UTC 24 hour day, not the BST one. The current rate is always the current rate.  This just makes the logic and state mappings so much easier to manage and the downside is negligible as those states are really only used as comparators in the graphing, and will be consistently calculated across the Daylight Savings changes.  I won't admit how much time I wasted before realising it was pointless !

### The device has the following states

_Current_Electricity_Rate_

The rate applicable to the current 30 minute charging period

_Daily_Average_Rate_

The mean of the 48 rates across the current 24 hour period (based on UTC time)

_Daily_Max_Rate_

The maximum rate in the current 24 hour period (based on UTC time)

_Daily_Min_Rate_

The minimum rate in the current 24 hour period (based on UTC time)

_Daily_Standing_Charge_

The daily charge that you pay for the electricity supply (this can be higher than some other suppliers)

_Current_From_Period_

Is used to show which of the 48 periods of 30 minutes you are in, useful for logging but also used to check if an update is actually required

_UTC_Today_

The UTC current day, also used to check if the daily stats need to be updated.  It currently forces and update at 18:00Z due to the timing of the rate updates from the API.  (The wholesale rates get published in CET late afternoon, the API returns using UTC and we are currently on BST and this creates a potential mismatch).  The max, min and average for the UTC day may/will change after the 18:00 refresh due to the mismatch between the wholesale rates being published in CET and the API returning UTC (and the 30 mins periods being defined in UTC).

## Creating Triggers

![Create kWh trigger](https://user-images.githubusercontent.com/12731595/79686646-e2521b80-8239-11ea-99e6-b3c6fbdd7a6b.png)

You can create triggers using the standard Indigo features for any of the device states.


