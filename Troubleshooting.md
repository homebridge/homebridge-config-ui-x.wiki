## NPM Registry Issues

Error messages include:

* Failed to check registry.npmjs.org for updates ...
* Failed to search the npm registry ...

**This is not an issue with Homebridge Config UI X in most cases.**

Look for these keywords in the error message to help troubleshoot the issue:

* `getaddrinfo` - your DNS resolver could not resolve `registry.npmjs.org`. Check your internet connection and DNS settings.
* `ETIMEDOUT` or `Timeout` - the request took to long, the npm registry may be down, slow, or you may have internet issues, check https://status.npmjs.org/.  Other potential sources can be broken ipv6 implementations, disabling ipv6 has been reported to resolve.
* `Request failed with status code 503` - the npm registry is down, check https://status.npmjs.org/.
* `certificate has expired` - check the date / time on your server is correct
* `certificate is not yet valid` - check the date / time on your server is correct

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
sudo npm install -g --unsafe-perm homebridge
```

## Error - update-node - Your version of Linux does not meet the GLIBC version

### If running on the Homebridge Raspbian Image

1 - Backup and make copy of config.
2 - Flash SD with newest Homebridge Image.
3 - Boot up Homebridge.
4 - Restore backup.
5 - Update plugins etc.
Check if everything works correctly (there are all devices, plug-ins, no errors in the logs, etc.).
If everything is ok, turn on Apple hubs.