This article describes how to swap from the depreciated [Standalone Mode](https://github.com/oznu/homebridge-config-ui-x/wiki/Standalone-Mode) to "service" using the provided [`hb-service`](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command) command.

## Advantages of Service Mode

Users running under [`hb-service`](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command) retain the same advantages of the depreciated Standalone Mode:

:heavy_check_mark: &nbsp; The UI remains online even if Homebridge is crashing due to a config error<br/>
:heavy_check_mark: &nbsp; Automatic start on boot<br/>
:heavy_check_mark: &nbsp; Automatic restart if Homebridge crashes<br/>

In addition, running in service mode (`hb-service`) provides many advantages to running in Standalone Mode:

:heavy_check_mark: &nbsp; A single service file for both Homebridge and the Homebridge UI<br/>
:heavy_check_mark: &nbsp; Persistent logs with automatic log rotation<br/>
:heavy_check_mark: &nbsp; The ability to download and truncate the log file from the Homebridge UI<br/>
:heavy_check_mark: &nbsp; Automated creation of default `config.json` and storage folders<br/>
:heavy_check_mark: &nbsp; Syntax validation and repair of the Homebridge `config.json` on start<br/>
:heavy_check_mark: &nbsp; The ability to clear the Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to remove selected accessories from Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to set the Homebridge `-D` debug, `-K` keep orphans, and `-I` insecure mode flags from the Homebridge UI<br/>
:heavy_check_mark: &nbsp; The ability to set the `DEBUG` and `NODE_OPTIONS` environment variables from the UI<br/>