This guide provides step-by-step instructions to show you how to install Homebridge on Windows 10 as a service so it will automatically start on boot.

- [Prerequisites](#prerequisites)
- [Install Homebridge](#install-homebridge)
  * [Step 1: Install Node.js](#step-1-install-nodejs)
  * [Step 2: Install Homebridge](#step-2-install-homebridge)
  * [Step 3: Setup Homebridge as a Service](#step-3-setup-homebridge-as-a-service)
- [Manage and Configure Homebridge](#manage-and-configure-homebridge)
  * [With the Homebridge Config UI X plugin](#with-the-homebridge-config-ui-x-plugin)
  * [Using the command line](#using-the-command-line)
- [How To Uninstall Homebridge](#how-to-uninstall-homebridge)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A computer running an update-to-date version of Windows 10 (this guide is based on 1903).
* Access to the PowerShell with Administrator Privileges.

In this guide, whenever you are asked to open a new PowerShell window, make sure you launch it with the **Run as Administrator** option:

![open-administrator-powershell](https://user-images.githubusercontent.com/3979615/62273346-ab0bc680-b480-11e9-9ab2-fc39d57f50f1.png)

# Install Homebridge

## Step 1: Install Node.js

Download Node.js from https://nodejs.org/en/download/ and run the installer with all the default options selected.

Open a new PowerShell window as administrator, then check that Node.js and NPM have installed correctly by running the following commands:

```powershell
# test node.js is working
node -v

# test npm is working
npm -v
```

## Step 2: Install Homebridge

From the PowerShell prompt, run the following command to install Homebridge and [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x):

```
npm install -g --unsafe-perm homebridge homebridge-config-ui-x
```

## Step 3: Setup Homebridge as a Service

To install Homebridge as a service we use the `hb-service` command provided by the [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) plugin:

```
hb-service install
```

If you see a Windows Firewall warning, make sure you grant Node.js permissions to access your private network.

# Manage and Configure Homebridge

## With the Homebridge Config UI X plugin

The [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) will allow you to install, remove and update plugins, and modify the Homebridge `config.json`.

To access the UI go to `http://localhost:8080` in your browser.

The default username is **admin** with password **admin**.

## Using the command line

To view your pairing QR code, you'll need to view the logs which are stored in the `$HOME\.homebridge\homebridge.log` file. You can view the from a PowerShell prompt with this command:

```
cat $HOME\.homebridge\homebridge.log -Wait -Tail 200
```

To edit your `config.json` file you can open the `$HOME\.homebridge\config.log` file in a code editor of your choosing ([VS Code](https://code.visualstudio.com/) is a good option with syntax checking).

**Do not edit the `config.json` file using the a word processor that does text formatting as this will corrupt the file.**

After making any changes to your `config.json` you need to restart Homebridge using by stopping and starting the service in Task Manager. You can also run this command from a PowerShell prompt:

```
hb-service stop
hb-service start
```

# How To Uninstall Homebridge

Delete the service:

```
hb-service uninstall
```

Remove Homebridge and Homebridge Config UI X:

```
npm uninstall -g homebridge homebridge-config-ui-x
```

You can optionally delete all Homebridge data stored in `$HOME\.homebridge` and uninstall Node.js.

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                       | File Location / Command                                    |
|-----------------------|------------------------------------------------------------|
| **Config File Path**  | `%HOMEPATH%\.homebridge\config.json`                       |
| **Storage Path**      | `%HOMEPATH%\.homebridge`                                   |
| **Restart Command**   | `hb-service restart`                                       |
| **Stop Command**      | `hb-service stop`                                          |
| **Start Command**     | `hb-service start`                                         |
| **View Logs Command** | `cat $HOME\.homebridge\homebridge.log -Wait -Tail 200`     |