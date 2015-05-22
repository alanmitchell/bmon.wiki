This documents gives specific instructions on how to set up a couple different types of sensors to post their data to BMON system.  In addition, general documentation is given to allow other sensors to post to BMON if they have Internet access ability and the ability to use the HTTP protocol to export data.

Specific instructions are provided for:

- [[Monnit Wireless Sensors|http://http://www.monnit.com/]]
- The [[Mini-Monitor]], a [[Raspberry Pi|https://www.raspberrypi.org/]] data acquistion system designed for the Alaska Housing Finance Corporation Building Monitoring project.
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