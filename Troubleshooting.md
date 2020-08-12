## NPM Registry Issues

Error messages include:

* Failed to check registry.npmjs.org for updates ...
* Failed to search the npm registry ...

This is not an issue with Homebridge Config UI X in most cases. 

Look for these keywords in the error message to help troubleshoot the issue:

* `getaddrinfo` - your DNS resolver could not resolve `registry.npmjs.org`. Check your internet connection and DNS settings.
* `ETIMEDOUT` - the request took to long, the npm registry may be down, slow, or you may have internet issues, check https://status.npmjs.org/.
* `Request failed with status code 503` - the npm registry is down, check https://status.npmjs.org/.

## Multiple Instances Of Homebridge Found Installed



