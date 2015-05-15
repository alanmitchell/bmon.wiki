You can have BMON send you a text message, an email, or a Pushover notification (explained later) if important sensor conditions occur, such as Alarm conditions or too low/high of temperatures.  These Alert conditions are set up through the BMON Admin interface.  To configure Alerts, you first must log into the Admin interface, as explained in [[this document|Adding Buildings and Sensors]].  Once into the Admin interface, there are two main tasks--adding Alert Recipients who are people that receive alert notifications, and adding the actual Sensor Alert Conditions.  This tasks are described in the sections below.

## Adding Alert Recipients

An Alert Recipient is a person who will receive a notification when an Alert occurs.  When the actual Alert Condition is set up, you will choose which Alert Recipients are notified for that Alert.  From the Home screen of the Admin interface, click the link shown below to add an Alert Recipient or change information about an existing recipient:

[[images/main_scr_config_alert.png]]

And then on the next screen, do as shown below to add a recipient:

[[images/add_alert_recip.png]]

The following screenshot shows the inputs used to describe an Alert Recipient:

[[images/alert_recip_edit.png]]

Enter a `Name` for the Alert Recipient and make sure the `Active` checkbox is checked (you can uncheck the `Active` box to temporarily disable sending messages to this recipient).

There are three different ways a Recipient can be notified: Email, cell phone text message, and a [[Pushover|https://pushover.net/]] notification.  Pushover is a special notification application that you can install on your smart phone for a one-time $5 charge.  Benefits of the application are discussed later.

One or more of these notification methods can be enabled for a Recipient.  The screenshot above shows the checkboxes for each method (`Send Email?`, `Send Text Message?`, and `Send Pushover Notification?`).  Simply check the boxes for the methods you would like to use.  If multiple boxes are checked, the Recipient will be notified by all of the enabled methods.

Each notification method has some associated inputs; there is no need to fill out inputs for notification methods that are not used.  The inputs are for the most part self explanatory.  Do note that when you enter a cell phone number for the text message method, enter all 10 digits and do not use any dashes or spaces in the number.  Select the cell phone carrier from the dropdown box; if a carrier is not available in the list, please contact the [[developer|Contact Info]] to have it added.

The Pushover notification service has some advantages relative to Email and Text:

- Messages from BMON will not be mixed in with your normal Email and Text messages.
- You can set up Quiet Hours in Pushover so that normal priority notifications will be quieted during those hours.
- BMON allows you to assign priorities to notifications.  Pushover can treat those priorities differently, producing more noticeable alert sounds for higher priorities.

## Adding Alert Conditions

You add an Alert Condition to a specific sensor in the BMON system.  So, you first need to access the screen that allows you to edit information about the particular Sensor.  To do this, return the `Home` screen by clicking the `Home` link in the upper left corner of whatever Admin screen you are currently on.  Next, click the `Sensors` link in the left column as shown below:

[[images/main_scr_config_sensor.png]]

Next, you need to find the Sensor that you want to configure an Alert condition for.  Remmber that you can Filter sensors by Building by using the Filter box at the right hand side of the screen.  Once you locate the Sensor, click it to bring up its Edit screen.

The Alert Condition section is at the bottom of the Sensor edit screen, as shown in the screenshot below:

[[images/add_alert_condx.png]]

