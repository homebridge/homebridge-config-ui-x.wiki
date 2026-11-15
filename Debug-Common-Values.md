<span align="center">

**🚧 This page is a work-in-progress**
<br><br>

</span>

These are logger names you can put in the `DEBUG` environment variable to get extra, low-level logs from the libraries Homebridge uses.

To set it in the UI, go to **Settings** > **Startup & Environment** and fill in the **DEBUG** field, then restart Homebridge. Child bridges also have their own **DEBUG** field in the plugin's bridge settings.

* Separate several names with a comma, for example `HAP-NodeJS:Accessory,ciao:Responder`.
* Use `*` to match many names at once, for example `HAP-NodeJS:*` turns on every HAP-NodeJS logger.
* Put `-` in front of a name to leave it out, for example `HAP-NodeJS:*,-HAP-NodeJS:EventEmitter`.

These logs can be very busy. Turn them off again when you have finished.

| Logger Names                                         | Description |
|------------------------------------------------------|-------------|
| **HAP-NodeJS**                                       |             |
| <code>HAP-NodeJS:Accessory</code>                    |             |
| <code>HAP-NodeJS:AccessoryInfo</code>                |             |
| <code>HAP-NodeJS:Advertiser</code>                   |             |
| <code>HAP-NodeJS:Camera:Controller</code>            |             |
| <code>HAP-NodeJS:Camera:RecordingManagement</code>   |             |
| <code>HAP-NodeJS:Camera:RTPProxy</code>              |             |
| <code>HAP-NodeJS:Camera:RTPStreamManagement</code>   |             |
| <code>HAP-NodeJS:Characteristic</code>               |             |
| <code>HAP-NodeJS:Controller:TransitionControl</code> |             |
| <code>HAP-NodeJS:ControllerStorage</code>            |             |
| <code>HAP-NodeJS:DataStream:Management</code>        |             |
| <code>HAP-NodeJS:DataStream:Parser</code>            |             |
| <code>HAP-NodeJS:DataStream:Server</code>            |             |
| <code>HAP-NodeJS:EventedHTTPServer</code>            |             |
| <code>HAP-NodeJS:EventedHTTPServer:Connection</code> |             |
| <code>HAP-NodeJS:EventEmitter</code>                 |             |
| <code>HAP-NodeJS:HAPServer</code>                    |             |
| <code>HAP-NodeJS:HKSV</code>                         |             |
| <code>HAP-NodeJS:Init</code>                         | The line that says HAP-NodeJS is starting, with its version. From HAP-NodeJS v2.3.1 (Homebridge v2.5.1); before, this line was under `HAP-NodeJS:Advertiser`. |
| <code>HAP-NodeJS:Remote:Controller</code>            |             |
| <code>HAP-NodeJS:Remote:GStreamer</code>             |             |
| <code>HAP-NodeJS:Service</code>                      |             |
| **Ciao**                                             |             |
| <code>ciao:Announcer</code>                          |             |
| <code>ciao:CiaoService</code>                        |             |
| <code>ciao:decoder</code>                            |             |
| <code>ciao:init</code>                               |             |
| <code>ciao:MDNSServer</code>                         |             |
| <code>ciao:NetworkManager</code>                     |             |
| <code>ciao:Prober</code>                             |             |
| <code>ciao:Responder</code>                          |             |
