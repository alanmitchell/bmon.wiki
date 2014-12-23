All of the data in the Building Monitoring System is stored in a [SQLite](http://www.sqlite.org/) database file.  The SQLite database file is stored as:

    <project root>/bmsapp/data/bms_data.sqlite

A cron script is set up to back that file up into the directory `<project root>/bmsapp/data/bak`.  The data file is gzipped and stored with a file name indicating when it was backed up.

Any ad hoc analysis of the data can be done by simply copying the SQLite data file or one of the backed up versions of the data file onto a separate system for analysis.  A number of client applications are available to display and query SQLite database data.  Most programming and scripting languages have drivers for accessing SQLite data