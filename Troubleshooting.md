If you are getting errors or need support this is the page for you.
## Forgot Password
If you have forgotten or lost the password you login with, or the one used to initially to set up, you will need to reset PlatySync.
## Bugs
If you find an inconsistency within schemas/rules/etc, your options are:
1. Refresh the page\
Web apps can occasionally get out of sync. A refresh can sometimes fix things.
2. Logout\
Force the app to reload your session by logging back in.
3. Use the Clear Cache option located on the settings screen\
![image](https://github.com/mattkrins/platysync/assets/2367602/268ff7d9-7594-4894-9805-f0f390422e8f)\
This button will clear the schema cache loaded on the server and reload the page.

## Reset PlatySync
In the event you need to delete existing settings and 'factory reset' PlatySync, follow these instructions.\
Locate the data directory for PlatySync (for windows this will be **%appdata%\cdapp**) and delete the filed named **database.sqlite**.\
This file contains application settings used by PlatySync, such as the initial password (encrypted).\
Application settings are stored separately from the schema configuration files, meaning you should not loose anything important. Force-reload the application in the browser and you should be re-presented with the initial [configuration screen](https://github.com/mattkrins/cdapp/wiki/Getting-started#part-2-running-and-configuring). Set the new password and your schemas should be ready to go. You will also need to re-configure any custom application settings which were reset.