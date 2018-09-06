This template can be used when configuring Apache as a reverse proxy for homebridge-config-ui-x:

```xml
<VirtualHost 10.0.69.116:80>
        ServerName homebridge.domain.com
        ServerAdmin me@domain.com
        DocumentRoot /var/www/html

        ErrorLog ${APACHE_LOG_DIR}/homebridge.error.log
        CustomLog ${APACHE_LOG_DIR}/homebridge.access.log combined

        <Location />
                ProxyPass http://localhost:8080/
                ProxyPassReverse http://localhost:8080/
                UseCanonicalName on
                ProxyPreserveHost on
                RewriteEngine on
                RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC]
                RewriteCond %{HTTP:CONNECTION} Upgrade$ [NC]
                RewriteRule .* ws://localhost:8080/{REQUEST_URI} [P]
        </Location>
</VirtualHost>
```