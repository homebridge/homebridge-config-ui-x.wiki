Homebridge Config UI X is supported by the [oznu/homebridge](https://github.com/oznu/docker-homebridge) docker image.

![Homebridge Config UI X Docker Settings](https://raw.githubusercontent.com/oznu/homebridge-config-ui-x/master/screenshots/homebridge-config-ui-x-docker-settings.png)

To enable Homebridge Config UI X start the container with the `HOMEBRIDGE_CONFIG_UI=1` environment variable. This is the only supported method of running the UI in Docker.

*This plugin will run as separate process to Homebridge when using Docker. This allows you to still access the web interface even if Homebridge is failing to start due to a config or plugin problem.*

#### Example:

```shell
docker run --name=homebridge --net=host -e HOMEBRIDGE_CONFIG_UI=1 oznu/homebridge
```

#### Docker Compose Example:

```yml
version: '2'
services:
  homebridge:
    image: oznu/homebridge:latest # use "raspberry-pi" instead of "latest" for arm devices
    restart: always
    network_mode: host
    volumes:
      - ./config:/homebridge
    environment:
      - PGID=1000
      - PUID=1000
      - HOMEBRIDGE_CONFIG_UI=1
      - HOMEBRIDGE_CONFIG_UI_PORT=8080
      - TZ="Australia/Sydney"
```


