This task involved investigation of the how the monitoring application will perform as the number of buildings, sensors, and historical readings grows.  A system consisting of 100 buildings and 20 sensors per building was simulated.  The sensors were simulated as posting data every 10 minutes.  The simulation started with 10 years of historical data in the sensor reading database, which resulted in sensor reading database of 20 GB in size.  For comparison, the current AHFC building monitoring database is 0.14 GB in size, so the simulated database is about 140 times larger.

There are two questions of interest:

* Does the system respond quickly enough to the users who are viewing the collected data?
* Will the system accept the rate of sensor readings being posted from the buildings?

Backup takes 12 minutes.
Note about archiving old data.
