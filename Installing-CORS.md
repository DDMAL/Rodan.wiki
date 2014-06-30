# Setting up CORS functionality

CORS functionality allows communication between Rodan and clients that are hosted on other domains.  Configuring CORS support on the Rodan server involves configuring Django and your web server.

## Configuring Django

The configuration variable for `django_cors_headers` must be uncommented in `settings_production.py`.  Only one of these requires changing - `CORS_ORIGIN_WHITELIST`.  The others should be fine with the values in the set in the `settings_production.py.example`.

### `CORS_ORIGIN_ALLOW_ALL`
Setting this to `True` will add `*` to the response header `Access-Control-Allow-Origin`.  You should probably keep this as `False` and specify allowed origins in `CORS_ORIGIN_WHITELIST`.

### `CORS_ORIGIN_WHITELIST`
This is a whitelist of origin IPs and/or domains that Django will allow access to.  It is recommended to add entries here instead of setting `CORS_ORIGIN_ALLOW_ALL` to `True`.

### `CORS_ALLOW_CREDENTIALS`
This tells Django whether to allow credential headers.  Keep this set to `True`.

### `CORS_EXPOSE_HEADERS`
This tells Django what headers to expose in responses.  The headers `Set-Cookie` and `Vary` are all that is required.

## Configuring your web server
Little needs to be done for the web server to be setup for CORS.  The example provided below is a site-specific for nginx on `rodan-dev.simssa.ca`.  

`
upstream rodan {
    server unix:/tmp/rodan.sock fail_timeout=0;
}

server {

    root /usr/share/nginx/www;
    index index.html index.htm;
    server_name rodan-dev.simssa.ca;
    error_log /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location /static {
        root /srv/webapps/Rodan/rodan;
        autoindex off;
    }

    location / {

        #add_header Access-Control-Allow-Headers 'X-CSRFToken,DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
        add_header Access-Control-Allow-Headers 'DNT,X-Mx-ReqToken,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';

        # Proxy pass to Rodan.
        proxy_http_version 1.1;
        proxy_pass http://rodan;
        proxy_pass_header Server;
        proxy_pass_header Set-Cookie;
        proxy_redirect off;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Scheme $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 10;
        proxy_read_timeout 60;
    }

    location /data {
        alias /mnt/rodan/rodan-dev.simssa.ca/data;
    }
}
`