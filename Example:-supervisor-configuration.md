/etc/supervisor/conf.d/rodan.conf:
````
[program:rodan]
command=/path_to_Rodan/gunicorn_start.sh
environment=PYTHON_EGG_CACHE="/tmp",DJANGO_SETTINGS_MODULE="rodan.settings"
directory=/path_to_Rodan
chown=www-data:www-data
user=www-data
autostart=true
autorestart=true
redirect_stderr=true
redirect_stdout=true

[program:rodan-celery]
command=/path_to_Rodan/celery_start.sh
environment=PYTHON_EGG_CACHE="/tmp"
directory=/path_to_Rodan
chown=www-data:www-data
user=www-data
autostart=true
autorestart=true
redirect_stderr=true
redirect_stdout=true
````

/etc/supervisor/conf.d/iipserver.conf (if IIP server is needed):
(Find `iipsrv.fcgi` in the installed directory of IIP server.)
(`FILESYSTEM_PREFIX` points to `MEDIA_ROOT`.)
````
[fcgi-program:iipserver]
command=/srv/fcgi-bin/iipsrv.fcgi
socket=unix:///tmp/%(program_name)s_1.sock
user=www-data
autostart=true
autorestart=unexpected
redirect_stderr=true
redirect_stdout=true
# KEEP FILESYSTEM_PREFIX same as the media path
environment=JPEG_QUALITY='100',MAX_LAYERS='4',MAX_CVT='7000',FILESYSTEM_PREFIX='/home/rodan/rodan_demo_data/'
````