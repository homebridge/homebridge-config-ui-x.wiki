This guide will show you how to setup [Homebridge](https://github.com/nfarina/homebridge) and [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) using `systemd` on Raspbian, Ubuntu or Debian based Linux.

## Step 1: Assume Root

All the steps in this guide assume you are running as the `root` user.

```shell
sudo su
```

## Step 2: Install Node.js and Homebridge

Install the LTS version of Node.js from the official repository, as well as additional dependencies:

```shell
curl -sL https://deb.nodesource.com/setup_12.x | bash -
apt-get install -y nodejs gcc g++ make python

# test node is working
node -v
```

<details>
<summary>Raspberry Pi 1 and Zero users click here for alternative Node.js installation instructions.</summary>
<br>

> The installation of Node.js on arm32v6 devices such as the Raspberry Pi 1 and Raspberry Pi Zero is not supported by the official repository using the steps above. Instead use the following commands to install Node.js.

```shell
# update repos and install deps
apt-get update
apt-get install -y gcc g++ make python

# install node and npm
curl -Lsf "https://unofficial-builds.nodejs.org/download/release/v12.13.0/node-v12.13.0-linux-armv6l.tar.gz" | tar xzf - -C /usr/local --strip-components=1 --no-same-owner

# test node is working
node -v
```

</details>

Now install Homebridge and Homebridge Config UI X:

```
npm install -g --unsafe-perm homebridge@latest homebridge-config-ui-x@latest
```

## Step 3: Create Homebridge Service User

This is the user Homebridge will run under.

```shell
useradd -m --system homebridge
```

This user will require password-less sudo permissions, to safely update your `/etc/sudoers` file run this command:

```shell
echo 'homebridge    ALL=(ALL) NOPASSWD: ALL' | sudo EDITOR='tee -a' visudo
```

## Step 4: Create Homebridge Storage Directory

This is where Homebridge will store all it's config and cache. Other plugins may also use this directory to store persistent data.

```shell
mkdir -p /var/lib/homebridge
```

## Step 5: Create Default config.json

Use the following command to create the default `config.json` file:

**Copy and paste this entire block into the terminal as one command!**

```shell
cat >/var/lib/homebridge/config.json <<EOL
{
    "bridge": {
        "name": "Homebridge",
        "username": "CB:22:3D:E2:CE:31",
        "port": 51826,
        "pin": "033-44-254"
    },
    "accessories": [],
    "platforms": [
        {
            "name": "Config",
            "port": 8080,
            "auth": "form",
            "theme": "teal",
            "restart": "sudo -n systemctl restart homebridge",
            "tempUnits": "c",
            "sudo": true,
            "log": {
                "method": "systemd"
            },
            "platform": "config"
        }
    ]
}
EOL
```

## Step 6: Create Systemd Service

Use the command below to create the required `/etc/systemd/system/homebridge.service` file:

**Copy and paste this entire block into the terminal as one command!**<br>
**Do not use a text editor. This template includes variables that get populated by bash as the command is executed.**

```shell
cat >/etc/systemd/system/homebridge.service <<EOL
[Unit]
Description=Homebridge
After=syslog.target network-online.target

[Service]
Type=simple
User=homebridge
EnvironmentFile=/etc/default/homebridge
ExecStart=$(which homebridge) \$HOMEBRIDGE_OPTS
Restart=on-failure
RestartSec=3
KillMode=process
CapabilityBoundingSet=CAP_IPC_LOCK CAP_NET_ADMIN CAP_NET_BIND_SERVICE CAP_NET_RAW CAP_SETGID CAP_SETUID CAP_SYS_CHROOT CAP_CHOWN CAP_FOWNER CAP_DAC_OVERRIDE CAP_AUDIT_WRITE CAP_SYS_ADMIN
AmbientCapabilities=CAP_NET_RAW

[Install]
WantedBy=multi-user.target
EOL
```

Use the command below to create the required `/etc/default/homebridge` file:

**Copy and paste this entire block into the terminal as one command!**<br>
**Do not use a text editor. This template includes variables that get populated by bash as the command is executed.**

```shell
cat >/etc/default/homebridge <<EOL
# Defaults / Configuration options for homebridge
# The following settings tells homebridge where to find the config.json file and where to persist the data (i.e. pairing and others)
HOMEBRIDGE_OPTS=-U /var/lib/homebridge -I

# If you uncomment the following line, homebridge will log more
# You can display this via systemd's journalctl: journalctl -f -u homebridge
# DEBUG=*

# To enable web terminals via homebridge-config-ui-x uncomment the following line
# HOMEBRIDGE_CONFIG_UI_TERMINAL=1
EOL
```

## Step 7: Fix Permissions

Ensure the `homebridge` user can access the storage directory:

```shell
chown -R homebridge: /var/lib/homebridge
```

## Step 8: Reload Systemd and Start Homebridge

This will ensure Homebridge starts on boot:

```shell
systemctl daemon-reload
systemctl enable homebridge
systemctl start homebridge
```

## Step 9: Manage and Configure Homebridge

To manage Homebridge go to `http://<ip of server>:8080` in your browser. For example, `http://192.168.1.20:8080`. From here you can install, remove and update plugins, modify the Homebridge config.json and restart Homebridge.

The default username is **admin** with password **admin**. Remember you will need to restart Homebridge to apply any changes you make to the `config.json`.

The Homebridge logs can be viewed using the web interface, but if you need to view them via the terminal run:

```
sudo journalctl -f -u homebridge
```

## Optional: Run Homebridge Config UI X in Standalone Mode

Homebridge Config UI X has the ability to run in Standalone Mode. When this mode is enabled the UI will run as a separate service to Homebridge. The main advantage of this is, should Homebridge be crashing due to a bad config or some other reason, you will still be able to access the UI to view the logs or restore a config backup.

https://github.com/oznu/homebridge-config-ui-x/wiki/Standalone-Mode#configure-standalone-mode-with-systemd

## Major Node.js Version Updates

This guide provides instructions on how to install the [current stable LTS](https://nodejs.org/en/about/releases/) version of Node.js. Should you need to upgrade to the next LTS in the future repeat the commands in Step 2 (this guide will be updated for each LTS).

After doing a major update to Node.js you will need to reinstall the plugin:

```shell
# cleanup
sudo npm uninstall -g homebridge-config-ui-x

# reinstall
sudo npm install -g --unsafe-perm homebridge-config-ui-x
```