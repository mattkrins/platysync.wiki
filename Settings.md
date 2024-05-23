## Application Settings
The settings tab allows configuration of application-wide options.

## About
Settings are saved into a settings.yaml file located at `%appdata%/settings.yaml`
***
#### Theme
Switch between light, dark and auto application themes. The default is auto, which uses the system/OS theme.

#### Log Level
Sets the level of which [logs](https://github.com/mattkrins/platysync/wiki/Troubleshooting#logging) should be recorded, primarily for debugging purposes. The default level is info.

#### Schema Location
The directory containing application schema files. Default location is `%appdata%/platysync/schemas`

#### Enable Run/Command Action
Enables action which can [execute](https://nodejs.org/api/child_process.html#child_processexeccommand-options-callback) arbitrary system processes/commands.\
Must be set manually via the `settings.yaml` file by adding `enableRun: true`\
**WARNING**: Enabling this setting can potentially introduce an [arbitrary code execution](https://en.wikipedia.org/wiki/Arbitrary_code_execution) exploit on your network.

## Additional Settings

### Server port
The PlatySync server port can be configured via the `settings.yaml` file by changing the `port` number. The Default port is `2327`.

### HTTPS
You can enable HTTPS / Encryption on the server by placing the `https.crt` and `https.key` files in the `%appdata%/platysync` directory.

### Host / Interface
By default PlatySync listens to host `0.0.0.0` (all interfaces).\
The listen host/interface can be configured via the `settings.yaml` file by changing the `host` string.