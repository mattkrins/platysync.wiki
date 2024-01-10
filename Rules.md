## About
Rules iterate over the data provided by connectors. Each row/object/etc is will be evaluated to establish if it should run an action/s.

## Settings
#### Primary Data Source & Primary Key
Select the connector which each set of conditions will evaluate and perform actions for.\
The primary key is used to uniquely identify each row/object. For example, you may want to select use the users.csv connector and the username column as the primary key.
#### Secondary Data Sources
If you want to perform actions on another connector, or add additional data to each row/object, then you can add an additional connector here.\
For example, if you have multiple CSV files for your user data, you could add each and the use column data from each one, so long as they each have a column which can be used to join it to the **primary key**. This is similar to an SQL table join.
#### Entry Display Name
Not required, but can be helpful identify each row/object in the interface.
#### Enabled/Disabled
Enables rule to be run via the dashboard and via schedules.

## Conditions

## Actions