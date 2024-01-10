If you are getting errors or need support this is the page for you.
## Forgot Password
If you have forgotten or lost the password initially used to set up cdapp, it is possible to reset the password.\
Locate the data directory for cdapp (for windows this will **%appdata%\cdapp**) and delete the filed named **database.sqlite**.\
This file contains application settings used by cdapp, such as the initial password (encrypted).\
Application settings are stored separately from the schema configuration files, meaning you should not loose anything important. Force-reload the application in the browser and you should be re-presented with the initial [configuration screen](https://github.com/mattkrins/cdapp/wiki/Getting-started-with-CDAPP#part-2-running-and-configuring). Set the new password and your schemas should be ready to go. You will also need to re-configure any custom application settings which were reset.