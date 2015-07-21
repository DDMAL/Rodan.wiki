In `/etc/nginx/nginx.conf`, we need to set the maximum client body size in `http` section to allow large resources to be uploaded:

`````
http {
     .......
     client_max_body_size 200M;
     .......
}
`````

Then, create a configuration file in `/etc/nginx/site-available/` and symlink it to `/etc/nginx/sites-enabled/`, as following:

- Without IIP server support:

````
    upstream rodan {
        server unix:/tmp/rodan.sock fail_timeout=0;
    }
    
    server {
        root /usr/share/nginx/www;
        index index.html index.htm;
        server_name rodan-dev.simssa.ca;
        error_log /var/log/nginx/error.log;
        access_log /var/log/nginx/access.log;
    
        # Static files
        location /static {
            root /srv/webapps/Rodan/rodan;
            autoindex off;
        }
    
        # Media files
        location /uploads {
            alias /home/rodan/rodan_data;
            autoindex off;
        }
    
        location / {
        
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
    }
````

- With IIP server support:

````
upstream iip {
    server unix:/tmp/iipserver_1.sock fail_timeout=0;
}


upstream rodan {
    server unix:/tmp/rodan.sock fail_timeout=0;
}

server {
    root /usr/share/nginx/www;
    index index.html index.htm;
    server_name 132.206.14.158; #rodan2.simssa.ca;
    error_log /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;

    location /static {
        root /home/rodan/Rodan/rodan;
        autoindex off;
    }

    location / {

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

    location /fcgi-bin/iipsrv.fcgi {
        fastcgi_pass   iip;
        fastcgi_param   PATH_INFO $fastcgi_script_name;
        fastcgi_param   REQUEST_METHOD $request_method;
        fastcgi_param   QUERY_STRING $query_string;
        fastcgi_param   CONTENT_TYPE $content_type;
        fastcgi_param   CONTENT_LENGTH $content_length;
        add_header 'Access-Control-Allow-Origin' '*';
    }
}
````