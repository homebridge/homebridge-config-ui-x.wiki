The Homebridge UI is built into the official [homebridge/homebridge](https://github.com/homebridge/docker-homebridge) Docker image and is always turned on. You do not need to install or enable it.

Once the container is running, open the UI in your web browser on port `8581`, for example `http://<your-server-ip>:8581`.

The UI is only supported when running in the [homebridge/homebridge](https://github.com/homebridge/docker-homebridge) Docker image. If you are still using the old `oznu/homebridge` image, change it to `homebridge/homebridge`.

To set up Homebridge with Docker, see [Install Homebridge on Docker](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker).
