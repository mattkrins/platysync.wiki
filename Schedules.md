## About
The Schedules tab can be used to run rules via a schedule, or when a file change is detected.

![image](https://github.com/mattkrins/platysync/assets/2367602/c21139ba-cc3a-4af3-bf20-8351feb1740a)

**Extensive testing should be conducted on rule/s before being scheduled to automatically run.**

#### Target Schema
Schema which rules belong to.
#### Rules
You can specify a single or many rules to run on the schedule.
Leave this field empty to run all rules on the schema.\
**Rules must be set to enabled to be run, regardless of if they are specified in a schedule.**
#### Schedule/Monitor
**Schedule** uses CRON expressions. Use an [online generator](http://www.cronmaker.com/) if needed.\
**Monitor** watches the file path for changes. The schedule will be run when a file change is detected.