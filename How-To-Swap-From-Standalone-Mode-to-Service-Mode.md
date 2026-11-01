This article describes how to swap from [Standalone Mode](https://github.com/homebridge/homebridge-config-ui-x/wiki/Standalone-Mode) to "service" using the provided [`hb-service`](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command) command.

Standalone mode was removed in Homebridge UI v5.0.0. If you still use it, follow these steps before you update the UI to v5 or later.

## Advantages of Service Mode

Users running under [`hb-service`](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command) retain the same advantages of the old Standalone Mode:

:heavy_check_mark: &nbsp; The UI remains online even if Homebridge is crashing due to a config error<br/>
:heavy_check_mark: &nbsp; Automatic start on boot<br/>
:heavy_check_mark: &nbsp; Automatic restart if Homebridge crashes<br/>

In addition, running in service mode (`hb-service`) provides many advantages to running in Standalone Mode:

:heavy_check_mark: &nbsp; Automatic creation of the systemd unit file<br/>
:heavy_check_mark: &nbsp; A single service file for both Homebridge and the Homebridge UI<br/>
:heavy_check_mark: &nbsp; Homebridge UI settings are pre-configured (you don't have to configure the log view etc.)<br/>
:heavy_check_mark: &nbsp; Persistent logs with automatic log rotation<br/>
:heavy_check_mark: &nbsp; The ability to download and truncate the log file from the Homebridge UI<br/>
:heavy_check_mark: &nbsp; Automated creation of default `config.json` and storage folders<br/>
:heavy_check_mark: &nbsp; Syntax validation and repair of the Homebridge `config.json` on start<br/>
:heavy_check_mark: &nbsp; The ability to clear the Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to remove selected accessories from Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to set the Homebridge `-D` debug, `-K` keep orphans, and `-I` insecure mode flags from the Homebridge UI<br/>
:heavy_check_mark: &nbsp; The ability to set the `DEBUG` and `NODE_OPTIONS` environment variables from the UI<br/>

## How To Migrate To Service Mode

Remove the `homebridge-config-ui-x` service:

```
sudo systemctl stop homebridge-config-ui-x
sudo systemctl disable homebridge-config-ui-x
sudo rm -rf /etc/systemd/system/homebridge-config-ui-x.service
```

Remove the `homebridge` service:

```
sudo systemctl stop homebridge
sudo systemctl disable homebridge
sudo rm -rf /etc/systemd/system/homebridge.service
```

Use `hb-service` to create the new service file:

```
sudo hb-service install --user homebridge --port 8080 -U /var/lib/homebridge
```

* `--user`: the user account homebridge should run as, if it does not exist it will be created.
* `--port`: the port the UI should run on.
* `-U`: the Homebridge storage directory, if it does not exist it will be created with the default `config.json` pre-configured.

That's it. You should be back up and running in "Service Mode". The UI will be on port `8080`, as set by `--port` above. The `hb-service` utility provides many useful commands for managing Homebridge from the command line, see the [[Homebridge Service Command]] wiki page for further details.

## Multiple Instances

`hb-service` can run multiple instances, but this is deprecated. Use [Child Bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges) instead where you can. See the [Multiple Instances](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command#multiple-instances) section of the Service Command wiki page.

```
sudo hb-service install --user homebridge --port 8081 --service-name homebridge-two -U /var/lib/homebridge-two 
```

## Docker

If you are running in Docker, you can migrate to "Service Mode" by pulling down the latest version of the [homebridge/homebridge](https://github.com/homebridge/docker-homebridge) Docker image. If your setup still uses the old `oznu/homebridge` image, change it to `homebridge/homebridge`.