## About
The Schedules tab can be used to run rules via a schedule, or when a file change is detected.\
#### Target Schema
Schema which rules belong to.
#### Rules
You can specify a single or many rules to run on the schedule.
Leave this field empty to run all rules on the schema.
#### Schedule/Monitor
**Schedule** uses CRON expressions. Use an [online generator](http://www.cronmaker.com/) if needed.\
**Monitor** watches the file path for changes. The schedule will be run when a file change is detected.