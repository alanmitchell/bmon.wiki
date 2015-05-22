This documents gives specific instructions on how to set up a couple different types of sensors to post their data to BMON system.  In addition, general documentation is given to allow other sensors to post to BMON if they have Internet access ability and the ability to use the HTTP protocol to export data.

Specific instructions are provided for:

- [[Monnit Wireless Sensors|http://http://www.monnit.com/]]
- The [[Mini-Monitor]], a [[Raspberry Pi|https://www.raspberrypi.org/]] data acquistion system designed for the Alaska Housing Finance Corporation (AHFC) Building Monitoring project.
- [[Kors HTTP Poster for Niagara AX|http://www.korsengineering.com/products/http-poster-for-niagara-ax/]], a software module that allows building control systems utilizing the Niagara AX software framework to export data via HTTP Internet transactions.

## [[Monnit Wireless Sensors|http://http://www.monnit.com/]]

Monnit wireless sensors transfer their collected data to the iMonnit Intenet site, where the data can viewed and the configuration of the sensor can be changed.  Fortunately, the iMonnit software has a feature that allows the wireless sensor data to be sent to a separate Internet site, such as a BMON web site.  To configure this feature for use with BMON, log in to the iMonnit system and select the sensor you wish to configure.  Use the image below to utilize the export feature:

[[images/monnit_01.png]]

And here is the dialog box that appears to allow you to configure the export of data to BMON:

[[images/monnit_02.png]]

On this screen, only one input needs to the entered, the `Connection Information (required)` input.  Here is a specific example of the input:

    https://bms.ahfc.us/readingdb/reading/{8}/store/?storeKey=123xyz890&val={18}&ts={4}

and here is the general form:

    [URL of BMON site]/readingdb/reading/{8}/store/?storeKey=[store key]&val={18}&ts={4}

You need to substitute the web URL for your BMON site in the `[URL of BMON site]` placeholder, and you need to substitute your Store Key in the `[store key]` placeholder. When you [[installed BMON on the web server|How to Install BMON on a Web Server]], you created and entered the Store Key as the `BMSAPP_STORE_KEY` setting in the BMON settings file.

After Saving the dialog box, sensor data should be forwarded to the BMON site after it arrives at the iMonnit site.  On the previous configuration dialog, there is a `Last Result` field that shows the result from the last sensor post to BMON.  It should say `1 readings stored successfully` if the process is working.  If not, an error message will appear in this field.

[[Mini-Monitor]]

The Mini-Monitor data acquisition system was developed for the AHFC Building Monitoring project.  It directly posts data to the BMON system.  As described in the [[Mini-Monitor Documentation|Mini-Monitor]], there are two critical entries for data posting in the Mini-Monitor settings file:

    POST_URL = '[URL of BMON site]/readingdb/reading/store/'
    POST_STORE_KEY = '[store key]'

`[URL of BMON site]` and `[store key]` have the same meaning as they did for the Monnit Wireless sensors.  More information on setting up the Mini-Monitor is provided in its documentation.

## [[Kors HTTP Poster for Niagara AX|http://www.korsengineering.com/products/http-poster-for-niagara-ax/]]

If you have a building DDC control system that utilizes the Niagara AX software platform (e.g. the Tridium Jace system), you can add a $100 software module from Kors Engineering that will allow you to post point values to the BMON system.  Documentation that comes with the Kors Poster module will assist in its install and set up.  You should use the `PeriodicTrackerExtension` for the Kors Poster, and the two key inputs in that extension are the `Url`, which should be:

    [URL of BMON site]/readingdb/reading/[Sensor ID]/store/

`[URL of BMON site]` has the same meaning as before.  For the `[Sensor ID]` placeholder, you need to create a unique Sensor ID for this point.  This will become the Sensor ID for this point in the BMON system.  The second important input is `Format`, which should be entered as:

    storeKey=[store key]&val=%newValue.value%

The `[store key]` placeholder has the same meaning as before.

The Kors Poster does not send any time information when it posts the point values.  BMON will timestamp the readings when they arrive at the BMON system.