The Homebridge UI provides the `hb-service` command which makes it easy to set up Homebridge as a service on Linux, macOS, FreeBSD and Windows.

- [Features](#features)
- [Requirements](#requirements)
- [Setup a Homebridge Service](#setup-a-homebridge-service)
    + [Linux](#linux)
    + [macOS](#macos)
    + [Windows](#windows)
- [Stopping the Service](#stopping-the-service)
- [Starting the Service](#starting-the-service)
- [Restarting the Service](#restarting-the-service)
- [View Logs](#view-logs)
- [Uninstalling](#uninstalling)
- [Multiple Instances](#multiple-instances)
- [Homebridge UI Port](#homebridge-ui-port)
- [Update Node.js](#update-nodejs)
- [Other Commands](#other-commands)

# Features

In addition to the features the Homebridge UI provides to all users, those who set up Homebridge using `hb-service` also get:

:heavy_check_mark: &nbsp; Automatic start on boot<br/>
:heavy_check_mark: &nbsp; Automatic restart if Homebridge crashes<br/>
:heavy_check_mark: &nbsp; The UI remains online even if Homebridge is crashing due to a config error<br/>
:heavy_check_mark: &nbsp; Persistent logs with automatic log rotation<br/>
:heavy_check_mark: &nbsp; The ability to download and truncate the log file from the UI<br/>
:heavy_check_mark: &nbsp; Automated creation of default `config.json` and storage folders<br/>
:heavy_check_mark: &nbsp; Syntax validation and repair of the Homebridge `config.json` on start<br/>
:heavy_check_mark: &nbsp; The ability to monitor and restart [child bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges)<br/>
:heavy_check_mark: &nbsp; The ability to clear the Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to remove selected accessories from Homebridge accessory cache from the UI<br/>
:heavy_check_mark: &nbsp; The ability to set the Homebridge `-D` debug, `-K` keep orphans, and `-I` insecure mode flags from the UI<br/>
:heavy_check_mark: &nbsp; The ability to set the `DEBUG` and `NODE_OPTIONS` environment variables from the UI<br/>

About the `config.json` check on start:

* If `config.json` is not valid JSON, `hb-service` backs it up as `config.json.invalid.<time>` in the storage folder and makes a new default `config.json`.
* From Homebridge UI v5.30.2, if `config.json` is there but can not be read (for example, it is owned by another user after a `sudo` command, or there is a disk error), `hb-service` leaves the file as it is, logs `Could not read ...`, and stops. It does not replace the file, because a new `config.json` has a new bridge username and pin, which would unpair your bridge from HomeKit. When it runs as a service, it is started again every few seconds and stops again each time, until the file can be read. Fix the file's owner or permissions, and it then starts as normal.


# Requirements 

To use the `hb-service` command you must have Homebridge and the Homebridge UI installed globally and be running a [supported version](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js) of Node.js (currently v22.20.0 or later, v24 or v26).

The `hb-service` command is intended for new Homebridge installations. If you already have Homebridge set up as a service using an alternative method you should not use these commands.

If you used the Raspberry Pi image, the Debian / Ubuntu `apt` package, the Synology package or Docker, Homebridge is already set up as a service for you. You do not need to run `hb-service install`, and some commands work differently or are not available.

Full step-by-step setup guides for each platform, including instructions on how to install Node.js can be found here:

* [Setup Homebridge on Debian or Ubuntu Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux)
* [Setup Homebridge on Red Hat, CentOS or Fedora Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Red-Hat%2C-CentOS-or-Fedora-Linux)
* [Setup Homebridge on Arch Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Arch-Linux)
* [Setup Homebridge on Windows](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10)
* [Setup Homebridge on macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS)

# Setup a Homebridge Service

The command to set up a service is basically the same on each platform.

### Linux:

💡 [Ubuntu / Debian / Raspberry Pi OS (or similar) users should follow this guide](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux)

On Linux and FreeBSD you need to use `sudo` and pass the `--user` attribute to specify for which user the service should be installed. If the user does not exist it will be created.

```
sudo hb-service install --user homebridge
```

### macOS:

On macOS you need to use `sudo` to do the initial installation. The Homebridge service will be set up using the user account you are currently logged in as and does not require sudo/root privileges once set up.

```
sudo hb-service install
```

### Windows:

On Windows 10 and 11 this command needs to be run in a Node.js command prompt running as Administrator. [See the full guide here](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10).

```
hb-service install
```

# Stopping the Service

On Linux and macOS, put `sudo` in front of the commands below. On Windows, run them without `sudo` from a Node.js command prompt running as Administrator.

These commands are not available inside Docker. Restart the container instead.

To stop the Homebridge service:

```
sudo hb-service stop
```

# Starting the Service

To start the Homebridge service:

```
sudo hb-service start
```

# Restarting the Service

To restart the Homebridge service:

```
sudo hb-service restart
```

# View Logs

To tail the Homebridge service logs at the command line run:

```
sudo hb-service logs
```

# Uninstalling

Run the following command to stop Homebridge and remove the service from your system:

```
sudo hb-service uninstall
```

This command is not available if you used the Raspberry Pi image, the Debian / Ubuntu `apt` package or the Synology package.


# Multiple Instances

**:bulb: Homebridge now supports [Child Bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges) which is an easier way to run multiple instances.**

**:warning: Multiple instance support is now deprecated, use [Child Bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges) instead.**

If you need to run more than one instance of Homebridge for whatever reason, you can use the `--service-name` flag to specify an alternate instance name. Note that `Homebridge` refers to the default instance.

You will also need to pass in the `--port` flag to specify which port you want the UI to run on. If a service is already running on that port you won't be able to install the service.

Create a new secondary instance:

```bash
# macOS:
sudo hb-service install --service-name homebridge-two --port 8582

# Windows (Administrator command prompt):
hb-service install --service-name homebridge-two --port 8582

# Linux:
sudo hb-service install --user homebridge --service-name homebridge-two --port 8582
```

To manage your secondary instances you need to pass the `--service-name` flag each time, for example:

> Tip: You can use the `-S` flag instead of `--service-name`.

```
sudo hb-service stop -S homebridge-two
sudo hb-service start -S homebridge-two
sudo hb-service restart -S homebridge-two
sudo hb-service logs -S homebridge-two
sudo hb-service uninstall -S homebridge-two
```

# Homebridge UI Port

The Homebridge UI uses port `8581` by default. You can set a different port during installation using the `--port` flag. For example:

```
sudo hb-service install --port 8080
```

On Linux, you also need to add `--user`, as shown in [Setup a Homebridge Service](#setup-a-homebridge-service). After installation, you can change the port from the UI in **Settings** > **Homebridge UI Port**.

# Update Node.js

> This feature is not available on Windows or FreeBSD.

The `hb-service update-node` command helps you update Node.js on Linux and macOS. 

This command checks how you previously installed Node.js, and installs the new version the same way. This is to ensure you don't end up with multiple copies installed.

To update to the latest LTS version of Node.js, or to the latest minor version of your current Node.js version (whichever is greater), run:

```
sudo hb-service update-node
```

This can move you to a new major version. For example, if you are on v22 and the latest LTS version is v26, it will install v26.

To install a specific version, you can add the version number to the command. For example, to install the latest v24 release:

```
sudo hb-service update-node 24
``` 

Or to install an exact version:

```
sudo hb-service update-node 22.20.0
```

The command will not install a version older than v22.12.0. Homebridge v2.6.0 and later need v22.20.0 or later, so do not choose an older v22 version than that. On 32-bit ARM systems (for example 32-bit Raspberry Pi OS), it will not install v24 or later, as Node.js only makes those versions for 64-bit systems. See [How To Update Node.js](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js) for the supported versions.

This command will only work when Node.js is installed in one of the following locations:

* Linux: `/usr/bin/node` or `/usr/local/bin/node`, or the Node.js that comes with the Homebridge `apt` package or Synology package
* macOS: `/usr/local/bin/node` (the official Node.js installer), or the Node.js that comes with the Homebridge macOS package

On Linux, your system also needs a recent enough GLIBC version. See [GLIBC requirements](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#error---update-node---your-version-of-linux-does-not-meet-the-glibc-version).

# Other Commands

As above, leave out `sudo` on Windows.

To check that the Homebridge UI is running (add `--port` if your UI does not use port `8581`):

```
sudo hb-service status
```

To rebuild all your plugins and other modules after you change your Node.js version yourself:

```
sudo hb-service rebuild --all
```

If you used the Raspberry Pi image, the Debian / Ubuntu `apt` package or the Synology package, you can install a plugin with `hb-service add`. See [How to Install Alternate Plugin Versions](https://github.com/homebridge/homebridge/wiki/How-to-Install-Alternate-Plugin-Versions).

To see all the commands, run `hb-service` with no command.
