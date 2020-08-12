## NPM Registry Issues

#### Failed to check registry.npmjs.org for updates
#### Failed to search the npm registry

This is not an issue with Homebridge Config UI X in most cases. Look for the key words in the error to troubleshoot the issue:

* `getaddrinfo` - your DNS resolver could not resolve `registry.npmjs.org`.
* `ETIMEDOUT` - the request took to long
* `Request failed with status code 503` - the npm registry is down, check https://status.npmjs.org/



