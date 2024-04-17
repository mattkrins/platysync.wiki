## About
Rules iterate over the data provided by connectors.\
Each row/object/etc is will be evaluated to establish if it should run an action/s.

## Settings
#### Primary Data Source & Primary Key
Select the [connector](https://github.com/mattkrins/platysync/wiki/Connectors) which each set of conditions will evaluate and perform actions for.\
The primary key is used to uniquely identify each row/object. For example, you may want to select the users connector and the username column as the primary key.
#### Secondary Data Sources
If you want to perform actions on another connector, or add additional data to each row/object, then you can add an additional connector here.\
For example, if you have multiple CSV files for your user data, you could add each and the use column data from each one, so long as they each have a column which can be used to join it to the **primary key**. This is similar to an SQL table join. Example:

![image](https://github.com/mattkrins/platysync/assets/2367602/c9ce02b8-d6ac-4ff9-9daf-bdf4fc76b5b7)


Additionally, each secondary connector can be individually configured:\
![image](https://github.com/mattkrins/platysync/assets/2367602/c4b03f3c-8fa4-4a48-a61b-ba0830652125)\
Some types of connectors will have additional options available to configure on this screen.

#### Entry Display Name
Not required, but can be helpful identify each row/object in the interface. Defaults to the primary key.
#### Enabled/Disabled
Enables rule to be run via schedule.\
**Before you enable/automate a rule, ensure you have thoroughly tested it manually using the run button on the rules page.**
#### Logging
- Disabled: No logging will be performed for this rule.
- Per-execution timestamp: One entry will be recorded on execution of the rule with basic **timestamp** data.
- Per-execution summary: One entry will be recorded on execution of the rule with a **summary** of action results.
- Per-execution summary (verbose): One entry will be recorded on execution of the rule with **full list** of action results.
- Per-entry summary: Many entries will be recorded, one for **every row/item** executed with a summary of actions performed.


## Conditions
All conditions will be evaluated and must be true for actions to be executed.\
For example, to run a rule on a specific group of users in your CSV, you may add the following condition:

![image](https://github.com/mattkrins/platysync/assets/2367602/265d5fd9-8448-453c-9a2d-39510008e20e)
![image](https://github.com/mattkrins/platysync/assets/2367602/0838a90a-273c-4a29-b25a-d1f3b76988ff)
![image](https://github.com/mattkrins/platysync/assets/2367602/8820e105-ab00-4d5e-934e-c0bf43edcf98)

There are various conditions/constraints which can be applied:\
![image](https://github.com/mattkrins/platysync/assets/2367602/16f3252c-01db-4c78-b772-c165c53871fd)\
Some conditions are only available to specific connectors. For example, security groups for LDAP users.

## Actions
Once all rule conditions are met, you can perform a one or many actions when:
* The rule initially runs: Run once
* For each row/object: Run iteratively for each row/object that met the conditions of the rule
* The rule is about to finish: Run once

![image](https://github.com/mattkrins/platysync/assets/2367602/c9c0b404-bd6c-4c1c-8f00-49a197f5820d)


Actions can move files, copy folders, print templated PDF documents, etc.\
For actions which run each row/object you can use the [templating](https://github.com/mattkrins/platysync/wiki/Templates) system to construct dynamic strings.\
You can also use the 'build data template' action to perform advanced data alterations before running actions further down the queue.

![image](https://github.com/mattkrins/platysync/assets/2367602/a5a193b6-463f-4039-a72c-698c982865fe)

Some actions are only available to specific connectors. For example, creating users in LDAP directories.

Once you have created a rule, you may want to consider automating it via a run [schedule](https://github.com/mattkrins/platysync/wiki/Schedules).