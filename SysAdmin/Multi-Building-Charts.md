The BMON system can create reports and charts that display data across multiple buildings.  However, each one of these multi-building reports needs to be configured in the Admin interface to the system.  

## Current Sensor Values Report

The first type of Multi-Building Report that will be discussed is the "Current Sensor Values" report.  Here is a sample report that shows the Domestic Hot Water temperatures being delivered to a number of buildings:

[[images/multi_cur_sample.png]]

The Value column shows the last value that each sensor has reported.  Two of the values are highlighted red because they have values that would trigger an [[Alert|Sensor Alerts]].  The `When` column indicates how long ago the sensor was reported.  The `Graph` column presents a simple graph of the values so it is easier to see where each reading falls within the range of values presently occurring.

To create this type of report, you first need to write down the Sensor IDs and the associated Building for each sensor that you want to include in the report.  Log into the Admin interface of BMON as described in [[this document|Adding Buildings and Sensors]], and click on the `Sensors` link on the left side of the page.  All of the Sensors currently entered into BMON will be shown.  Find the sensors that you want to include in your report, perhaps using the Filter feature shown present on the right side of the page, which allows you to narrow the list to a particular building.  Once you have found a sensor to include, write down it's Sensor ID, which is the text that appears prior to the colon.  Also write down the Building name associated with the Sensor. In the sample shown below, two different Sensor IDs are highlighed in yellow:  `28.EFED4C050000` and `Burt158_alarm_code`.

[[images/sensor_ids.png]]

Once you have collected the Building names and Sensor IDs to include in your report, return to the Admin Home screen by clicking the `Home` link in the upper left of the page.  Then click the `Multi building charts` link as shown below:

[[images/main_scr_config_multi.png]]

Then click the `Add multi building chart` button shown below to add a new Multi-Building report.

[[images/add_multi.png]]

Here are sample inputs for creating a multi-building Current Sensor Values report:

[[images/multi_cur_edit.png]]

