There does not yet exist a way to do systematic troubleshooting. However, we encourage you to isolate your issues into the smallest parts possible and come up with a way to test each issue. 

For example, if you have permissions trouble or errors installing npm, solve that problem first by using any error messages to search for solutions. Once that problem is solved, move on to the next problem.

### Homebridge Troubleshooting

- [Home](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting)
- [Debug Mode](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#debug-mode)
- [Validate `config.json` Format](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#validate-configjson-format)
- [Understanding Where Your Files Are (macOS)](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#understanding-where-your-files-are-macos)
- [Reset Pairing/Accessories](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#reset-pairingaccessories)
- [Home Can't Connect To Accessory](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#home-cant-connect-to-accessory)
- [Examine Logs For Errors](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#examine-logs-for-errors)
- [Error - Not A Valid Username](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#error---not-a-valid-username)
- [Error - `EADDRINUSE`](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#error---eaddrinuse)
- [Best HomeKit App](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting#best-homekit-app)

### Homebridge UI Troubleshooting (on this page)

- [Home](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting)
- [Errors During Installation](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#errors-during-installation)
- [NPM Install-Script Approval](#npm-install-script-approval)
- [The Homebridge UI Will Not Load](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#the-homebridge-ui-will-not-load)
- [Home App Says Accessory Already Added](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#home-app-says-accessory-already-added)
- [My iOS App Can't Find Homebridge](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#my-ios-app-cant-find-homebridge)
- [homebridge.local Stops Working After Enabling Matter](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#homebridgelocal-stops-working-after-enabling-matter)
- [NPM Registry Issues](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#npm-registry-issues)
- [Eero Routers](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#eero-routers)
- [Multiple Instances Of Homebridge Found Installed](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#multiple-instances-of-homebridge-found-installed)
- [Unable To Find Homebridge Installation](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#unable-to-find-homebridge-installation)
- [Error - `update-node` - Your Version Of Linux Does Not Meet The GLIBC Version](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#error---update-node---your-version-of-linux-does-not-meet-the-glibc-version)

## Errors During Installation

Make sure you installed the package with `sudo`. Most installation errors can be fixed by removing the Homebridge UI and reinstalling:

```shell
# cleanup
sudo npm uninstall -g homebridge-config-ui-x

# reinstall
sudo npm install -g --allow-scripts=homebridge-config-ui-x,@homebridge/node-pty-prebuilt-multiarch,macos-temperature-sensor,osx-temperature-sensor homebridge-config-ui-x
```

Make sure you are running [supported versions of node and npm](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js).

## NPM Install-Script Approval

Newer npm versions require the caller to explicitly approve installation scripts for globally installed packages. A globally installed package cannot approve its own dependencies through its `allowScripts` configuration. This affects native Homebridge UI installations on Linux, macOS, and Windows. See [issue #3021](https://github.com/homebridge/homebridge-config-ui-x/issues/3021).

If installation reports `npm warn install-scripts` with packages not covered by `allowScripts`, required native installation scripts may have been skipped even if npm reports that packages were added successfully. With `--strict-allow-scripts`, npm reports `ESTRICTALLOWSCRIPTS` instead.

For an installation managed through global npm commands, reinstall Homebridge and the UI with explicit script approval:

```shell
sudo npm install -g --allow-scripts=homebridge-config-ui-x,@homebridge/node-pty-prebuilt-multiarch,macos-temperature-sensor,osx-temperature-sensor homebridge homebridge-config-ui-x
```

On Windows, run the same command without `sudo` from an administrator Node.js command prompt.

After installation completes successfully, restart an existing service with `hb-service restart` (use `sudo` on Linux). For a new installation, continue with the service setup step in your platform's installation guide.

The approval list covers the Homebridge UI and its native dependencies, including the macOS temperature sensors. It does not approve the optional `@scarf/scarf` reporting script, so npm may still warn about that script. That warning alone does not indicate a failed native installation.

These instructions apply to global npm installations. For installations managed through the Homebridge apt package or Docker image, follow the update instructions for that installation method.

## The Homebridge UI Will Not Load

If the UI does not appear at all, or it sits on **Waiting for the Homebridge UI server...**, then the UI is not running or cannot be reached. Homebridge itself may still be running normally — the UI is a separate web server that runs alongside it.

**1. Check the address.** By default the UI runs on port `8581`, for example `http://homebridge.local:8581` or `http://<your-server-ip>:8581`. If `homebridge.local` does not work, try the IP address of your server instead.

**2. Start the service.** From a terminal on the server:

```shell
sudo hb-service start
```

If it is already running but not answering, restart it:

```shell
sudo hb-service restart
```

You can check whether the UI is running with `sudo hb-service status`.

**3. Read the logs.** These will usually say why it stopped:

```shell
sudo hb-service logs
```

On Windows, run these commands without `sudo` from a Node.js command prompt running as Administrator.

See [Homebridge Service Command](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command) for the full list of commands.

### Other setups

- **Docker** — restart the container, as the UI runs inside it. See [Enabling UI with Docker](https://github.com/homebridge/homebridge-config-ui-x/wiki/Enabling-UI-with-Docker).
- **Not using `hb-service`** — since Homebridge UI v5.0.0, the UI only runs when Homebridge is started with `hb-service`. This includes the old standalone mode, which was removed. See [Manual Configuration](https://github.com/homebridge/homebridge-config-ui-x/wiki/Manual-Configuration) and [Standalone Mode](https://github.com/homebridge/homebridge-config-ui-x/wiki/Standalone-Mode).
- **Behind a reverse proxy** — check the proxy is running and still pointing at the right port. See [Reverse Proxy: Nginx and SSL](https://github.com/homebridge/homebridge-config-ui-x/wiki/Reverse-Proxy:-Nginx-and-SSL) or [Reverse Proxy: Apache](https://github.com/homebridge/homebridge-config-ui-x/wiki/Reverse-Proxy:-Apache).

## Home App Says Accessory Already Added

To fix this, [Reset Homebridge](https://github.com/homebridge/homebridge/wiki/Connecting-Homebridge-To-HomeKit#how-to-reset-homebridge).

## My iOS App Can't Find Homebridge

Try the following:

1. Try a different mDNS advertiser. In the UI, go to **Settings**, open the **Network** section, and change **mDNS Advertiser** (for example to Avahi, Ciao or Bonjour HAP). See [the wiki](https://github.com/homebridge/homebridge/wiki/mDNS-Options) for more details.
2. iOS DNS cache has gone stale or gotten misconfigured. To fix this, turn airplane mode on and back off to flush the DNS cache.

## homebridge.local Stops Working After Enabling Matter

If the UI no longer loads at `http://homebridge.local` (or your hostname) but still works via the IP address, the Matter bridge's own mDNS responder may be competing with your system's mDNS service (such as avahi) for IPv4 traffic on port 5353.

To fix this, make the Matter mDNS responder IPv6-only:

1. In the UI, go to **Settings** and enable **Disable IPv4 (Matter)** (requires Homebridge v2.2.0 and UI v5.26.0 or later).
2. For Matter child bridges, the same toggle is in the plugin's bridge settings.
3. Restart Homebridge.

This is safe on almost all networks — Matter requires IPv6, and Apple hubs communicate with Matter devices over IPv6. See [mDNS Options](https://github.com/homebridge/homebridge/wiki/mDNS-Options) for the full explanation.

## NPM Registry Issues

Error messages include:

* Failed to check registry.npmjs.org for updates ...
* Failed to search the npm registry ...

**This is not an issue with the Homebridge UI in most cases.**

Look for these keywords in the error message to help troubleshoot the issue:

* `getaddrinfo` - your DNS resolver could not resolve `registry.npmjs.org`. Check your internet connection and DNS settings.
* `ETIMEDOUT` or `Timeout` - the request took too long, the npm registry may be down, slow, or you may have internet issues, check https://status.npmjs.org/.  Other potential sources can be:
  - broken IPv6 implementations, disabling IPv6 has been reported to resolve or 
  - DOS filters on https://registry.npmjs.org/, stopping homebridge for an hour should reset them.
* `Request failed with status code 503` - the npm registry is down, check https://status.npmjs.org/.
* `certificate has expired` - check the date/time on your server is correct
* `certificate is not yet valid` - check the date/time on your server is correct

## Eero Routers

If you are using an Eero brand router, see [How To Fix Eero Router Internet and DNS Connectivity Issues](https://github.com/homebridge/homebridge-raspbian-image/wiki/How-To-Fix-Eero-Router-Internet-and-DNS-Connectivity-Issues).

## Multiple Instances Of Homebridge Found Installed

This message will be displayed when the UI has found multiple copies of Homebridge installed in different locations. This is usually caused by multiple versions of Node.js installed using different methods.

See the following guides to fix your setup:

* [How To Fix Node.js Install Issues On Linux](https://github.com/homebridge/homebridge/wiki/How-To-Fix-Node.js-Install-Issues-On-Linux)
* [How To Fix Node.js Install Issues On macOS](https://github.com/homebridge/homebridge/wiki/How-To-Fix-Node.js-Install-Issues-On-macOS)

## Unable To Find Homebridge Installation

This message is displayed when the UI cannot find the Homebridge package. Try installing it:

```
sudo npm install -g homebridge
```

## Error - `update-node` - Your Version Of Linux Does Not Meet The GLIBC Version

The `hb-service update-node` command checks whether your system meets its GLIBC requirement. If the check fails, it reports `Your version of Linux does not meet the GLIBC version requirements to use this tool to upgrade Node.js`.

To check your GLIBC version, run `getconf GNU_LIBC_VERSION` on Linux or Raspberry Pi OS.

| To Install Node.js: | Needed `GLIBC` Version |
|:-------------------:|:----------------------:|
|         `22`        |        `>=2.28`        |
|         `24`        |        `>=2.28`        |
|         `26`        |        `>=2.28`        |

These are the GLIBC minimums checked by the [current Homebridge updater](https://github.com/homebridge/homebridge-config-ui-x/blob/latest/src/bin/platforms/linux.ts). See [supported Node.js versions](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js) before choosing a version. Meeting the GLIBC minimum alone does not guarantee compatibility with every platform or native plugin.

Older Homebridge UI versions may enforce a higher GLIBC requirement. If the error reports a higher minimum than this table, check your Homebridge UI version and update it to a version compatible with your current Node.js installation before retrying. An OS upgrade may not be necessary if your system already meets the current requirement.

If your system's GLIBC version is below the required minimum, upgrade to an operating system release that provides a supported version. Depending on your distribution and upgrade path, you may be able to upgrade in place or may need to rebuild your setup. Create a [Homebridge backup](https://github.com/homebridge/homebridge/wiki/Backup-and-Restore) before upgrading. If you perform a fresh installation, restore the backup to recover your configuration and HomeKit pairing information. For SD-card installations, using a new card lets you retain the existing card as an additional backup.

It is also recommended that you shut down your Apple Home hubs during the update and turn them on again after the update is complete.
