Calculated Fields are used for two purposes:

- to calculate new sensor readings from other readings that are in the sensor database.
- to add sensor readings gathered from the Internet.  The current implementation allows for acquistion of temperature and wind speed data from Internet weather services.

A Calculated Field uses the same editing form in BMON as a standard Sensor does.  So, to add a Calculated Field, you follow the normal procedure for adding a Sensor, as described in [[this document|Adding Buildings and Sensors]].  The important configuration differences relative to a standard sensor are:

- For a Calculated Field, you need to create your own Sensor ID for the calculated field.  The Sensor ID must be unique across the entire BMON set of Sensors.  The Sensor ID needs to be 30 characters or less, using numbers and letters but no spaces.
- In the Sensor editing form, you need to make sure that the `Calculated Field` box is checked.

The BMON system processes Calculated Fields every one-half hour.  If the calculated fields involve sensors that report more frequently than every half hour, multiple calculated sensor readings will be generated at each half-hour processing interval to match up with the frequency of the source sensors.

We will start by explaining the second use of Calculated Fields, i.e. gathering data from Internet Weather Services.

## Acquiring Weather Data from the Internet

BMON can currently access outdoor dry-bulb temperature and wind speed data from the National Weather Service and from the Weather Underground service.  Here is an example of the needed configuration for the National Weather Service:

[[images/calc_ex1.png]]

In the top box, a Sensor ID has been created, in this example: `elmendorf_temp`.  `Title` and `Unit` entries are filled out as they are for standard sensors.  The `Calculated Field` box must be checked.  For gathering outdoor dry-bulb temperature, the `Transform or Calculated Field Function Name` must contain the value `getInternetTemp` (correct capitalization is critical and must be as shown).  Finally, the `Function Parameters in YAML form` box must have an entry of `stnCode: ` plus a 4 character [[National Weather Service station code|http://www.weather.gov/]], in this example (there must be a space after the colon):

    stnCode: PAED

The only changes necessary to acquire a wind speed value in miles per hour is to enter `getInternetWindSpeed` into the `Transform or Calculated Field Function Name` box, change the `Unit` to `velocity: mph`, and enter an appropriate Sensor ID and Title.

---

The Weather Underground service has a broader variety of weather stations, including personal weather stations.  To gather temperature or wind data from this service, you must first acquire a [[Weather Undergroup API Key|http://www.wunderground.com/weather/api/]] and enter that key into the [[BMON Settings File|How to Install BMON on a Web Server]] as the `BMSAPP_WU_API_KEY` setting (restarting the Django web application after changing a setting is necessary).

Here is a sample configuration for acquiring temperature data from the service:

[[images/calc_ex2.png]]

The key differences from the National Weather Service configuration are:

- `getWUtemperature` must be entered into the `Transform or Calculated Field Function Name` box.  If you are acquiring wind speed data, then the correct entry is `getWUwindSpeed`.  Capitalization must be as shown.
- The `Function Parameters` box must contain a `stn` entry for the main weather station you want data from and an optional `stn2` code for a weather station to use as a backup in case the primary station is not available.  An example entry is:

```
    stn: pws:KAKANCHO124
    stn2: pws:MD0691
```

For how to form station codes, see the [[Weather Underground API documentation|http://www.wunderground.com/weather/api/d/docs?d=data/index]] for the `query` pararmeter. In this example, two personal weather stations are being used with station IDs of `KAKANCH0124` and `MD0691`.


## Converting On/Off Events into Runtime Fraction

Some sensors record the precise time of On and Off events.  An example of such a sensor is a Monnit Dry Contact sensor.  This sensor posts a reading every time its two contacts are closed or are opened, and the sensor is often used to record when a device turns on and turns off.  As well as seeing the exact times that a device turned on and turned off, it is often useful to record the *percentage of time* that the device was on during evenly spaced intervals.

To provide this addtional information, a special Calculated Field function is provided in BMON.  The function will create a separate "sensor" in the BMON system that shows the fraction of time that a device was On for every half-hour interval (or other user-configurable interval).  This function is called `runtimeFromOnOff`, and here is an example of its use:

[[images/calc_ex3.png]]

The `Unit` entry generally should be `runtime: Runtime Fraction` or `fraction: Occupied Fraction`.  `runtimeFromOnOff` must be entered as the `Transform or Calculated Field Function Name`.  Finally, you need to provide the Sensor ID of the sensor that records the precise On and Off times (that sensor needs to report a value of 1 when the device turns on and a value of 0 when the device turns off).  That Sensor ID is entered as the `onOffID` parameter in the `Function Parameters` box:

    onOffID: 29631

In this example, the Sensor ID is `29631`, an ID of a Monnit Dry Contact sensor.  By default, this function will calculate the runtime fraction for every half-hour interval.  If you would like to use a different interval, add a second line to the `Function Parameters` box.  For the above example, the following would be the entry for calculating 15 minute runtime fractions:

    onOffID: 29631
    runtimeInterval: 15

This special runtime function is also useful with Motion or Occupancy Sensors and 1-wire Motor Sensors used with the [[Mini-Monitor]].

## Mathematical Calculated Fields

Unlike [[Transform Expressions]], there is unfortunately no general method for creating calculated fields through use of math expressions.  Instead, there are a number of predetermined functions available for creating calculated fields from existing sensor values.  The table below shows the functions available and use of the functions is explained in the section following the table.

|Function Name|Expression Performed|
|-------------|--------------------|
|linear|`slope * val + offset`<br>`slope` default is 1.0<br>`offset` default is 0.0|
|AminusB|`A - B`|
|AplusBplusCplusD|`A + B + C + D`<br>`C` default is 0.0<br>`D` default is 0.0|
|fluidHeatFlow|`flow * (Thot - Tcold) * multiplier * (1.0-heat_recovery)`<br>`heat_recovery` default is 0.0|

Each one of these functions can create a Calculated Field based by applying a mathematical expression to a number of variables.  The mathematical expression that is used is shown in the `Expression Performed` column of the table above.  Each expression has a number of variables.  Each variable can either be a number or Sensor ID (at least *one* of the variables *must* be a Sensor ID).  Variables may have default values, as indicated in the table above.  If a variable has a default value, it does not need to appear in the `Function Parameters` configuration box.  Here is an example for the `linear` function:

[[images/calac_ex5.png]]

In this example, there already is a sensor that reports the firing rate of a boiler as a percentage value varying from 0 to 100.  We now want to create a Calculated Field that displays the rate of natural gas use of the boiler, expressed in Btu/hour.  Because the gas use and the firing rate of the boiler are linearly related, we can use the `linear` Calculated Field function to create this gas usage field.  Multiplying the firing rate by 1500 will give the gas usage in Btu/hour since the maximum gas usage of the boiler is 150,000 Btu/hour; a 100 firing rate times 1500 gives a gas usage of 150,000.

The `linear` function has three variables: `val`, `slope`, and `offset`.  For our example, our conversion multiplier of 1500 is the `slope` variable, and you can see its entry in the `Function Parameters` in the above screenshot.  The `offset` variable is not needed in this application; BMON has a default value of 0.0 for this variable, which is correct for our application, so therefore we need not provide the variable in the `Funcation Parameters` box.  Finally, the `val` variable will be used for the Firing Rate sensor values that we are using to calculate gas usage.  Since this variable needs to be filled in with sensor values, *we need to preface the variable with `id_`* to indicate that this variable is a set of sensor values.  Then, the value provided for the variable in the `Function Parameters` box is a Sensor ID:

    id_val: Burt158_firing_rate

The `id_` prefix on the variable `val` indicates that the variable will be taken from an existing sensor.  `Burt158_firing_rate` is the Sensor ID of the firing rate sensor.

So, every 30 minutes BMON will gather up all of the `Burth158_firing_rate` sensor readings that have not already been used previously in this calculation, and BMON will multiply the by 1500 to create additional sensor readings for the `Burt158_boiler_gas` sensor.

Here is a more complicated example that creates a Calculated Field that estimates the natural gas usage of a sidewalk snowmelt system based on measuring supply and return temperatures and the runtime of a circulating pump:

[[images/calc_ex6.png]]

The Calculated Function being used here is the `fluidHeatFlow` function, as described in the table above.  You can see in the `Function Parameters` box that the `heat_recovery` variable is *not* provided in the configuration of this Calculated Field.  Therefore, the `heat_recovery` variable will assume its default value of 0.0.  Three of the variables in the math expression for the `fluidHeatFlow` function come from existing sensor values: `flow`, `Thot`, and `Tcold`.  In the `Function Parameter` box, these variable names are prefaced by the `id_` prefix, indicating the values provided are Sensor IDs.  The `multiplier` variable is not a sensor value but instead the constant 14960.0.

Finally, you can see that the `flow` variable appears in the `Function Parameter` box as `id_flow_sync`.  As explained before, the `id_` prefix indicates that the variable comes from a Sensor.  The `_sync` suffix indicates that the final calculated values for the new sensor (`manor_snw1_gas`) should be synchronized on the timestamps of this sensor. The other input sensor values (`Thot` and `Tcold`) will be interpolated to these timestamp values when the calculation occurs.  If you have multiple sensor values entering into a Calculated Field, you can add the suffix `_sync` to the variable whose timestamp values should be used for the resulting calculated values.


## Entering Sensor IDs for Calculated Fields

You must use the `_sync` suffix to identify the sensor to synchronize on; otherwise code will just use the sensor ID that appears first in a Python dictionary, which is not predictable.