## Upgrading Version
If you encounter any bugs or issues, or want the latest features, you will need to **upgrade**. 
To do so, head to the [releases](https://github.com/mattkrins/platysync/releases) page.\
Open the latest release version tag and read the release notes. If any additional upgrade instructions are available here please follow them.

Download the latest release zip.\
If you were running PlatySync as a windows service, you will need to uninstall the service with `npm run service-uninstall`.\
Delete everything (keep node_modules to save bandwidth) in the old installation directory and replace with the contents of the downloaded release zip.\
Run `npm install` in the installation directory and the new version should be ready to go.\
Run `npm run service-install` where needed.

If you encounter any problems, check out [this](https://github.com/mattkrins/platysync/wiki/Troubleshooting) page.