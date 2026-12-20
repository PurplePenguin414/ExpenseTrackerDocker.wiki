# Reverse Proxy and HTTPS

The container listens on `127.0.0.1:3010` only. To reach it from outside, put a reverse proxy in front of it and serve it over HTTPS. This app handles financial records and receipt images, so don't expose it over plain HTTP.

## 1. DNS

Create an `A` record for your chosen subdomain (for example `sidejobs.example.com`) pointing at your server's public IP.

If your DNS is on Cloudflare, set the record to **DNS only** (grey cloud) while you request the certificate. Check that it resolves:

```
getent hosts sidejobs.example.com
```

## 2. Apache

Enable the proxy modules once:

```
a2enmod proxy proxy_http
```

Create `/etc/apache2/sites-available/sidejobs.example.com.conf`:

```
<VirtualHost *:80>
    ServerName sidejobs.example.com

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:3010/
    ProxyPassReverse / http://127.0.0.1:3010/

    ErrorLog ${APACHE_LOG_DIR}/sidejobs-error.log
    CustomLog ${APACHE_LOG_DIR}/sidejobs-access.log combined
</VirtualHost>
```

Enable it and reload:

```
a2ensite sidejobs.example.com.conf
systemctl reload apache2
```

## 2 (alternative). Nginx

```
server {
    listen 80;
    server_name sidejobs.example.com;

    client_max_body_size 12m;

    location / {
        proxy_pass http://127.0.0.1:3010;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`client_max_body_size` matters because receipts can be up to 10 MB and Nginx's default limit is 1 MB.

## 3. HTTPS with Let's Encrypt

```
certbot --apache -d sidejobs.example.com
```

(Use `certbot --nginx -d ...` for Nginx.) Say yes when it offers to redirect HTTP to HTTPS. Certbot installs a renewal task automatically.

## 4. Test

Open `https://sidejobs.example.com`. You should get the login page with a padlock.

## Notes

- Keep the port binding as `127.0.0.1:3010:3000` in `docker-compose.yml`. Changing it to `3010:3000` would expose the app directly, bypassing HTTPS.
- If you can't get a certificate and you're using Cloudflare, check that the record is not proxied (orange cloud) during issuance.
