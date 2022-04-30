<p align="center">
  <a href="https://github.com/homebridge/homebridge"><img src="https://user-images.githubusercontent.com/3979615/78117996-11067e80-7452-11ea-98e9-62b5f46a1ab5.png" width="250"></a>
</p>

# Homebridge Setup Guides

These guides will show you how to setup Homebridge and Homebridge Config UI X as a service on your platform.

* <img src="https://user-images.githubusercontent.com/3979615/78118327-9853f200-7452-11ea-88aa-5e57ebcf3070.png" alt="homebridge-raspbian-image" height="16px" width="16px"/> [Setup Homebridge using the official Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started)
* <img src="https://user-images.githubusercontent.com/3979615/59594350-07b45b80-9137-11e9-85fd-e75093ba91a4.png" alt="raspbian" height="16px" width="16px"/> [Setup Homebridge as service a Raspberry Pi (Raspbian)](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-&-Systemd-(Raspbian,-Ubuntu,-Debian))
* <img src="https://user-images.githubusercontent.com/3979615/59595664-93c78280-9139-11e9-83dc-4d6f9405e788.png" alt="linux" height="16px" width="16px"/> [Setup Homebridge as service on Linux (Debian/Ubuntu)](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-&-Systemd-(Raspbian,-Ubuntu,-Debian))
* <img src="https://user-images.githubusercontent.com/3979615/59593218-e0f52580-9134-11e9-8b77-585755af5d99.png" alt="windows" height="16px" width="16px"/> [Setup Homebridge as service on Windows 10](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-on-Windows-10)
* <img src="https://user-images.githubusercontent.com/3979615/59594157-b015f000-9136-11e9-93cb-c9d9773ec9e8.png" alt="macos" height="16px" width="16px"/> [Setup Homebridge as service on macOS](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-UI-on-macOS)
* <img src="https://user-images.githubusercontent.com/3979615/59594527-56fa8c00-9137-11e9-937b-32092dfcff41.png" alt="docker" height="16px" width="16px"/> [Setup Homebridge using Docker](https://github.com/nfarina/homebridge/wiki/Install-Homebridge-on-Docker)
* <img src="https://user-images.githubusercontent.com/3979615/78118531-dc46f700-7452-11ea-95e5-977f79d1904f.png" alt="synology-dsm" height="16px" width="16px"/> [Setup Homebridge on a Synology NAS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Synology-DSM)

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