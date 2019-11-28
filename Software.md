# Overview
The major software components are:
* Flask - Web server system
* Sqlite - SQL Server
* Raspberry Pi OS - used for cron
* ChartJS - Used to render the chart
* JQuery
* BootStrap

# Python library requirements:
* pytz
* Flask
* Flask-Session

# Logger
The logger.py is setup to run off of a cron job every minute.  This allows the logger to query the 3 channels of the ADC and write the values to the Sqlite database.
Steps:
1. Query the DB for the current cook (null end time), if no current cook, end.
2. Query the three inputs
3. Write to the DB.

The logger accesses the DB separately from the web app, this could probably be improved.

# WebSite
The flask website has a single layer, most display code is stored in the __init__.py file

## Data Access Layer
Each table has a Data Access Layer i.e. CookDL.py and TempDL.py. These libraries do all of the data access and hydration into objects that are used by the interface.

## Session
The current cookId being viewed is stored in the session. This is controlled by the Session.py file.  Flask_Session is being used setup for disk sessions.  Simple, and it works.

## Page Overview
index - Show the main view including the current cook (or selected cook, depending)
Major Features:
* Charts current cook including all three sensors and the two targets.
* Auto update checkbos - when checks the graph auto updates every 10 seconds.
editcook - Starts a cook, or ends one if there is a current one active.
selectcook - shows all historical cooks for review.  Also allows deleting of cooks


