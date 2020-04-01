<p align="center">
  <a href="https://github.com/homebridge/homebridge"><img src="https://raw.githubusercontent.com/homebridge/branding/master/logos/homebridge-wordmark-logo-vertical.svg" width="250"></a>
</p>

# Homebridge Setup Guides

These guides will show you how to setup Homebridge and Homebridge Config UI X as a service on your platform.

* [Setup Homebridge using the official Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started)
* [Setup Homebridge as service a Raspberry Pi (Raspbian)](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-&-Systemd-(Raspbian,-Ubuntu,-Debian))
* [Setup Homebridge as service on Linux (Debian/Ubuntu)](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-&-Systemd-(Raspbian,-Ubuntu,-Debian))
* [Setup Homebridge as service on Windows 10](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-on-Windows-10)
* [Setup Homebridge as service on macOS](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-UI-on-macOS)
* [Setup Homebridge using Docker](https://github.com/nfarina/homebridge/wiki/Install-Homebridge-on-Docker)
* [Setup Homebridge on a Synology NAS](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Synology)

# Homebridge Service Helper

Homebridge Config UI X provides a command called `hb-service` which makes it easy to setup Homebridge as a service on Linux/Raspbian, macOS and Windows 10.

Documentation for the `hb-service` command can be found here:

*  [[Homebridge Service Command]]

# Reverse Proxy / SSL Setup

The best way to add SSL/TLS to the Homebridge Config UI X interface is by using Nginx (preferred) or Apache as a reverse proxy.

* [[Nginx Reverse Proxy config for Homebridge Config UI X|Reverse Proxy: Nginx and SSL]]
* [[Apache Reverse Proxy config for Homebridge Config UI X|Reverse Proxy: Apache]]

# Config Options

A full list of all the available config options for Homebridge Config UI X can be found here:

* [[Homebridge Config UI X Config Options|Config Options]]
* [[Homebridge Config UI X Themes|Themes]]

# Plugin Developers

Any Homebridge plugin developer can add support for the Plugin Settings GUI by adding a schema file to their project. Full documentation for the Homebridge Plugins Settings GUI schema can be found here:

* [[Homebridge Plugin Settings GUI Documentation|Developers: Plugin Settings GUI]]