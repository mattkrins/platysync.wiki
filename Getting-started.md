## Introduction
PlatySync is a free, open source application that helps automate workflows which take input data such as CSV files and perform conditional actions based on the data of each row. For more information, see [About PlatySync](https://github.com/mattkrins/platysync/wiki/About).

This guide assumes you want install the user version of the application, and not the developer version.\
If you wish to contribute to the project then check out [this](https://github.com/mattkrins/platysync/wiki/Contributing) page.

_Note: this project has not been tested in a Linux or Mac environment, only **Windows**._\
If you encounter any bugs, please submit them as an [issue](https://github.com/mattkrins/platysync/issues).

## Part 1: Installing

If you do not already have a [node](https://nodejs.org) environment configured, head over to [download](https://nodejs.org/en/download) page and install the latest version (including [npm](https://nodejs.org/en/learn/getting-started/an-introduction-to-the-npm-package-manager)).

PlatySync was developed on node version `18.18.0` but has been tested on v20 and will likely work on newer versions.

Download the most recent version of PlatySync from the [releases](https://github.com/mattkrins/platysync/releases) page.\
Extract the archive whereever you would like PlatySync to be installed and run:
```bash
$ npm install
```
Then, if you would like to install the app as a windows service, run `npm run service-install`\
The Windows service installs via [WinSW](https://github.com/winsw/winsw) and can be [customised](https://github.com/winsw/winsw/blob/v3/docs/xml-config-file.md) via `service.xml` as required.

If you want to serve the application and access it from another device, then you will likely need to allow port `2328` through your firewall.

## Part 2: Running and Configuring
If you installed as a windows service, start the service via windows services mmc, or run `npm run service-start`.\
Otherwise standard node environment rules apply. Run:
```bash
$ npm start
or
$ node server.js
```
In your preferred web-browser, navigate to `http://localhost:2327` (replacing localhost with the IP of the service if accessing remotely).
You will be presented with the first run page used to configure the administrator account:

![image](https://github.com/mattkrins/platysync/assets/2367602/16cd7e19-2024-450b-8721-e27cf6de35ea)

Configure the username and password for the initial administrator / default account to login. You can add more users later.

The PlatySync application is now configured and ready for use. General application settings can be found on the settings tab.

Next up, learn how to create an application [schema](https://github.com/mattkrins/platysync/wiki/Schemas).