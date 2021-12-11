This page provides general instructions on how to install the beta / test version of Homebridge Config UI X.

To install the test version:

```
sudo npm install -g --unsafe-perm homebridge-config-ui-x@test
```

Restart the service to take affect.

Alternatively, you can install beta / test versions via the UI directly:

![install-alternate-version](https://user-images.githubusercontent.com/3979615/145662378-5b0844ad-af6d-49a7-b51c-7ded003f5637.png)

---

To revert back to the latest stable version:

```
sudo npm install -g --unsafe-perm homebridge-config-ui-x@latest
```

Restart the service to take affect.

If you are currently running a beta / test version of Homebridge Config UI X you will receive an update notification in the UI when a stable build is released with the changes from test. You can safely update from beta back to stable from within the UI.

If you are currently running on a beta / test version and need to update to the latest beta / test version, you will need to do so via the command line.