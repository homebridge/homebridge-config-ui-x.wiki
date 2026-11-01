This page is intended for users who want to set up the Homebridge UI by hand, for example to run it with their own service manager instead of using `hb-service install`.

Most users do not need this page. To set up Homebridge and the UI as a service the normal way, see the guide for your platform:

* [Raspberry Pi](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Raspbian)
* [Debian or Ubuntu Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux)
* [macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS)
* [Windows](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10)
* [Docker (Linux)](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker)

----

**Since Homebridge UI v5.0.0, the UI only runs when Homebridge is started with [`hb-service`](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command).** Adding the `config` platform to your `config.json` and starting Homebridge with the `homebridge` command does not start the UI.

## Install

Install Homebridge and the Homebridge UI using npm:

```
sudo npm install -g --allow-scripts=homebridge-config-ui-x,@homebridge/node-pty-prebuilt-multiarch,macos-temperature-sensor,osx-temperature-sensor homebridge homebridge-config-ui-x
```

The `--allow-scripts` option allows the Homebridge UI and its native dependencies to run their installation scripts. Newer npm versions require explicit approval for these scripts during global installs. See [npm install-script approval](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#npm-install-script-approval) for details.

## Run With Your Own Service Manager

Use `hb-service run` as the start command for your service. It starts both Homebridge and the UI, and restarts Homebridge if it stops. For example:

```
hb-service run -U /var/lib/homebridge
```

* `-U` is your Homebridge storage folder. If you leave it out, `hb-service` uses `/var/lib/homebridge` on Linux and `~/.homebridge` on macOS and Windows.
* Run it as a normal user, not as `root`.
* Set your service manager to start it on boot, and to start it again if it stops.

When it starts, `hb-service run` creates the storage folder and a default `config.json` if they do not exist. It also adds the UI's `config` platform block if it is missing.

The UI will then be available on port `8581`, for example http://localhost:8581.

## Config

The UI's settings live in the `config` platform block in your `config.json`:

```json
"platforms": [
    {
      "platform": "config",
      "name": "Config",
      "port": 8581
    }
]
```

You can change most settings from the **Settings** page in the UI. All config options are [listed here](https://github.com/homebridge/homebridge-config-ui-x/wiki/Config-Options).

*Docker users do not need to do any of this. The UI is always turned on in the Docker image. [See wiki for details](https://github.com/homebridge/homebridge-config-ui-x/wiki/Enabling-UI-with-Docker).*

## Accessory Control

The UI allows you to view and control some types of Homebridge accessories from your web browser.

This needs Homebridge to run in insecure mode. `hb-service` turns this on by default. See [Enabling Accessory Control](https://github.com/homebridge/homebridge-config-ui-x/wiki/Enabling-Accessory-Control) for how to turn it on or off, and how to choose which bridges the UI can control.

## Log Viewer Configuration

You no longer need to set up the log viewer.

`hb-service` writes the Homebridge log to `homebridge.log` in your Homebridge storage folder, and the UI reads it from there. The old `log` options (`method`, `path`, `service` and `command`) no longer do anything.

You can still control how big the log file gets with `log.maxSize` and `log.truncateSize`. See [Config Options](https://github.com/homebridge/homebridge-config-ui-x/wiki/Config-Options#log).

## Sudo Mode

The `sudo` and `restart` options no longer do anything. The UI works out for itself when it needs to use `sudo`.

## Enabling SSL

You can run the UI over an encrypted HTTPS connection.

The easiest way is from the UI: go to **Settings**, open the **Security** section, and use **Enable HTTPS**. You can upload your own certificate files or use a self-signed certificate.

You can also set the `ssl` options in `config.json` yourself:

```json
"platforms": [
    {
      "platform": "config",
      "name": "Config",
      "port": 8581,
      "ssl": {
        "key": "/path/to/privkey.pem",
        "cert": "/path/to/fullchain.pem"
      }
    }
]
```

Or if using a **PKCS#12** certificate you can setup SSL like this:

```json
"platforms": [
    {
      "platform": "config",
      "name": "Config",
      "port": 8581,
      "ssl": {
        "pfx": "/path/to/cert.pfx",
        "passphrase": "sample"
      }
    }
]
```

Restart Homebridge and the UI after changing these settings.
