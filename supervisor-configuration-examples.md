/etc/supervisor/supervisord.conf:

````
; supervisor config file

[unix_http_server]
file=/var/run/supervisor.sock   ; (the path to the socket file)
chmod=0700                       ; sockef file mode (default 0700)

[supervisord]
logfile=/var/log/supervisor/supervisord.log ; (main log file;default $CWD/supervisord.log)
pidfile=/var/run/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
childlogdir=/var/log/supervisor            ; ('AUTO' child log dir, default $TEMP)

; the below section must remain in the config file for RPC
; (supervisorctl/web interface) to work, additional interfaces may be
; added by defining them in separate rpcinterface: sections
[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock ; use a unix:// URL  for a unix socket

; The [include] section can just contain the "files" setting.  This
; setting can list multiple files (separated by whitespace or
; newlines).  It can also contain wildcards.  The filenames are
; interpreted as relative to this file.  Included files *cannot*
; include files themselves.

[include]
files = /etc/supervisor/conf.d/*.conf
````

/etc/supervisor/conf.d/rodan.conf:
````
[program:rodan]
command=/srv/webapps/Rodan/gunicorn_start.sh
environment=PYTHON_EGG_CACHE="/tmp",DJANGO_SETTINGS_MODULE="rodan.settings"
directory=/srv/webapps/Rodan
chown=www-data:www-data
user=www-data
autostart=true
autorestart=true
redirect_stderr=true
redirect_stdout=true

[program:rodan-celery]
command=/srv/webapps/Rodan/celery_start.sh
environment=PYTHON_EGG_CACHE="/tmp"
directory=/srv/webapps/Rodan
chown=www-data:www-data
user=www-data
autostart=true
autorestart=true
redirect_stderr=true
redirect_stdout=true
````