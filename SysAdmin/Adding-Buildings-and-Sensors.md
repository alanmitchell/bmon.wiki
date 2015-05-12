To start using the BMON system, Sensors and Buildings must be added to the system.  A Sample building and a Sample sensor were added to BMON when it was installed on the web server.  This document will show how to add your actual buildings and sensors to the system.  (The sample building and sensor can be deleted once at least one actual building and sensor are added to the system.)

## Logging into BMON's Admin Interface

Adding sensors and general configuration of BMON occur through the *Admin* interface.  To access the Admin interface, navigate to `<site URL>/admin/` in your browser; for the AHFC BMON system, that URL is [[https://bms.ahfc.us/admin/]].  Once there, you will be presented with a Log In page.  During installation of BMON on the web server, a *super user* account was created; that username and password can be used to intially log into the system.  After the logging in as the superuser, you can create additional Users that can access the Admin interface, each with a different username, password, and editing privileges.  These new Users are created in the *Users* section of the Admin interface.

## Adding a Building

Once logged in, the following screen should appear; click the *Buildings* link as shown to access the part of the Admin interface that allows you to configure buildings.

[[images/main_scr_add_bldg.png]]

Once in the Buildings section of the Admin interface, you will see the list of buildings that have already been entered into the system.  If the system is new, only the Sample Building will be shown.  In the screenshot below, a number of buildings have already been configured.  As the image shows, click the *Add building* button to add another building.

[[images/add_bldg.png]]

An *Add building* page will appear, and the top portion of the page contains the essential inputs for adding a new building:

[[images/bldg_edit.png]]

Here are the inputs for entering a new building:

**Title:**  Enter the name of this building as you want it to appear in all of the reports and graphs.

**Current Operating Mode:**  (Optional) This input indicates the current operating mode of the building.  The input is only used when evaluating [[Sensor Alerts]], which are discussed elsewhere.  Until you start using Sensor Alerts, you can leave this input at its default value, '------'.

**Latitude** and **Longitude:**  The BMON system allows viewing of the monitored buildings on a Map.  Enter the Latitude and Longitude of the building, in decimal format, so it is properly placed on the map.  You can determine the lat/lon from Google Maps using [[these instructions|https://support.google.com/maps/answer/18539?hl=en]].


