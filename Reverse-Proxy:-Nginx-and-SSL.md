If you wish to enable secure connections to your [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) instance you can use any suitable [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) to achieve this. For example, Nginx.

[Nginx](https://nginx.org/) is a free, open source web server which can also be used as a reverse proxy, load balancer and HTTP cache and run on [Linux](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/#installing-prebuilt-debian-packages), [macOS](https://formulae.brew.sh/formula/nginx) and [Windows](https://nginx.org/en/docs/windows.html).

If you only need HTTPS, the Homebridge UI can also do this by itself, without a reverse proxy. Go to **Settings**, open the **Security** section, and use **Enable HTTPS**. See [Enabling SSL](https://github.com/homebridge/homebridge-config-ui-x/wiki/Manual-Configuration#enabling-ssl).

How to initially setup Nginx and generate your SSL certificates will depend on what system you are using. [This guide](https://webcodr.io/2018/02/nginx-reverse-proxy-on-raspberry-pi-with-lets-encrypt/) shows how to get Nginx and Let's Encrypt up and running on Debian Linux / Raspbian.

**Assistance with your personal reverse proxy setup is not in scope of this project. This is not a guide explaining how to setup Nginx or Let's Encrypt. Do not use the issue tracker to raise issues related to this.**

Once you have Nginx and an SSL certificate installed on your system create a new vhost config:

```nginx
server {
  listen 80;
  server_name example.com; # replace with your domain

  location / {
    return 301 https://$host$request_uri;
  }
}

server {
  listen 443 ssl;
  server_name example.com www.example.com; # replace with your domain
 
  ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem; # replace with path to cert
  ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem; # replace with path to key

  ssl_session_cache           builtin:1000  shared:SSL:10m;
  ssl_protocols               TLSv1.2 TLSv1.3;
  ssl_ciphers                 EECDH+ECDSA+AESGCM:EECDH+aRSA+AESGCM:EECDH+ECDSA+SHA512:EECDH+ECDSA+SHA384:EECDH+ECDSA+SHA256:ECDH+AESGCM:ECDH+AES256:DH+AESGCM:DH+AES256:RSA+AESGCM:!aNULL:!eNULL:!LOW:!RC4:!3DES:!MD5:!EXP:!PSK:!SRP:!DSS;
  ssl_prefer_server_ciphers   on;
  ssl_stapling                on;
  ssl_stapling_verify         on;

  location / {
    proxy_pass                  http://127.0.0.1:8581; # replace 8581 with the port the ui is running on
    proxy_http_version          1.1;
    proxy_buffering             off;
    proxy_set_header            Host $host;
    proxy_set_header            Upgrade $http_upgrade;
    proxy_set_header            Connection "Upgrade";
    proxy_set_header            X-Real-IP $remote_addr;
    proxy_set_header            X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

Test the configuration before reloading Nginx:

```shell
sudo nginx -t
```

If the test succeeds, reload Nginx using your system's service manager. HTTPS is enabled by `listen 443 ssl`; do not add the removed `ssl on` directive. See the [Nginx SSL documentation](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl).
