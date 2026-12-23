**To enable accessory control Homebridge must be running in insecure mode.**

*Insecure mode, as its name suggests, is not secure. Anyone with network access to your Homebridge server port and pin will be able to control your accessories. Unless exposing the Homebridge port to the internet, this will generally not be a problem as access will be limited to people already on your local network. Remote access via a home hub (Apple TV, HomePod etc.) will still be secure. Enable at your own risk.*

### Homebridge UI

When Homebridge runs as a service using [`hb-service`](https://github.com/homebridge/homebridge-config-ui-x/wiki/Homebridge-Service-Command), insecure mode is turned on by default. This includes the Raspberry Pi image and the Debian / Ubuntu `apt` package.

To turn it on or off:

1. Go to **Settings** in the side menu.
2. Open the **Startup & Environment** section.
3. Toggle **Enable UI Accessory Control**.
4. Restart Homebridge.

On Docker, insecure mode is off by default. You can turn it on with the same setting.

### Choose Which Bridges The UI Can Control

The UI can control accessories on your main bridge, your child bridges and other Homebridge instances on your network that use the same PIN and are in insecure mode.

To stop the UI controlling a bridge, go to **Settings**, open the **Startup & Environment** section, and click **Accessory Control Lists**. This option only shows when **Enable UI Accessory Control** is on.

### Cameras

From Homebridge UI v5.31.0, the Accessories page shows a recent picture on the tile of each camera and doorbell. Open the tile to start the live view.

To turn this off, go to **Settings**, open the **Display** section, and turn off **Camera snapshots and live view**.

### Command Line

If you start Homebridge yourself, add the `-I` flag:

```
homebridge -I
```

Note that the Homebridge UI itself only runs when Homebridge is started with `hb-service`.
