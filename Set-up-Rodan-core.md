# Prerequisites

* a Mac or a linux distribution (Ubuntu in this documentation)
* `sudo` access
* Python 2.7.x
* `git`


# Set up the environment

### Get the Rodan source
You should check out the latest version from GitHub.  Make sure to do a recursive clone for populating all submodules.

    $> git clone --recursive https://github.com/DDMAL/Rodan.git

In these instructions, $RODAN_HOME is assumed to be the absolute path where you have checked out the Rodan source code.

### Install RabbitMQ

Rodan uses [Celery](http://www.celeryproject.org) for performing all image manipulation operations. Celery uses the RabbitMQ back-end for message passing. You should follow the [instructions for installing RabbitMQ on your machine](http://www.rabbitmq.com/download.html).

### Create a Python virtual environment

We're using [virtualenv](http://www.virtualenv.org/en/latest/) to manage the server environment.  (A virtual environment allows you to have multiple Python "environments" on the same machine.  For more info, visit the [virtualenv homepage](http://virtualenv.readthedocs.org/en/latest/)).

    $> sudo pip install virtualenv

Create a virtual environment.

    $> cd $RODAN_HOME
    $> virtualenv --no-site-packages rodan_env

(Note: from now on, we'll assume we're in $RODAN_HOME.)

We just created a virtual environment - `rodan_env` is the directory in which all our Python modules we install will reside (but not our source).  The parameter `--no-site-packages` means that we did not wish to install anything at this time (but we will in a moment). 

### Activate virtual environment

    $> source rodan_env/bin/activate

Note that your prompt looks like the following:
    
    (rodan_env)$>

Whatever Python modules are installed from now on will only be available while in this virtual environment.  (To exit your virtual environment, simply use the command `deactivate`.)

### Install PostgreSQL (optional)

Install PostgreSQL and its dev package (on ubuntu, `libpq-dev`) first. Then uncomment `#psycopg2==2.5.4` in `requirements.txt`.

### Install dependencies

You may need libraries before compiling the Python packages. On ubuntu, they are `libpython-dev`, `lib32ncurses5-dev`, `libxml2-dev` and `libxslt1-dev`.

Install all the dependencies.

    (rodan_env)$> pip install -r requirements.txt

`pip` is a Python program that lets you install Python modules with (relative) ease.  The contents of `requirements.txt` contain all the Python modules we can install using `pip`.


### Configure database

The Rodan source comes with an example settings file called `settings_production.py.example`.  First, make a copy of this file as `settings_production.py`.

    (rodan_env)$> cp rodan/settings_production.py.example rodan/settings_production.py

You should edit the `rodan/settings_production.py` file to correspond with your environment. For beginning development, the default sqlite3 database settings should be fine; however, you may wish to move to a more complete database system like PostgreSQL.

##### sqlite3

sqlite3 settings will look like:

    $>DATABASES = {
    $>    'default': {
    $>        'ENGINE': 'django.db.backends.sqlite3',
    $>        'NAME': 'rodan.sqlite3',
    $>        'USER': '',
    $>        'PASSWORD': '',
    $>        'HOST': '',
    $>        'PORT': ''
    $>    }
    $>}

Once you have verified your settings, you can sync the Rodan models with the database.

    (rodan_env)$> python manage.py makemigrations
    (rodan_env)$> python manage.py syncdb

When prompted, create a superuser.  Make sure to remember your password!


### Set up PostgreSQL database trigger for WebSocket messaging

Install Redis as a global Python package.

Set up PostgreSQL database trigger in database `rodan`. You may need to log to PostgreSQL as superuser while indicating the database: `sudo -u postgres psql rodan`. Install Python language extension (in Ubuntu, the package is `postgresql-plpython`), and create this language with superuser of PostgreSQL:

````
CREATE LANGUAGE plpythonu;
````

Then create Python function in PostgreSQL as root user:

````
CREATE OR REPLACE FUNCTION publish_message(notify text) RETURNS void AS $$		
     import json
     import redis

     info = notify.split('/')
     status = info[0]
     model = info[1].replace('rodan_','')	
     uuid = info[2].replace('-','')

     data = {
         'status': status,
         'model': model,
         'uuid': uuid
     }

     r = redis.StrictRedis("localhost", 6379, db=0)
     r.publish('rodan:broadcast:rodan', json.dumps(data))

$$ LANGUAGE plpythonu;
````

Grant the execution permission of this function to user `rodan`:

````
GRANT EXECUTE ON FUNCTION publish_message(notify text) TO rodan;
````

##### PostgreSQL

For PostgreSQL, The database should be created and granted to a user for Rodan to access. PostgreSQL settings will look like:

    $>DATABASES = {
    $>    'default': {
    $>        'ENGINE': 'django.db.backends.postgresql_psycopg2',
    $>        'NAME': 'rodan',
    $>        'USER': 'rodan',
    $>        'PASSWORD': 'PW',
    $>        'HOST': 'localhost',
    $>        'PORT': '5432'
    $>    }
    $>}

Once you have verified your settings, you can sync the Rodan models with the database.

    (rodan_env)$> python manage.py makemigrations
    (rodan_env)$> python manage.py syncdb

And create a superuser:

    (rodan_env)$> python manage.py createsuperuser

### Setup Celery Queue

You should set up Celery and RabbitMQ as necessary. If you just want the default account information that comes with Rodan, you should set up RabbitMQ like this:

    (rodan_env)$> sudo rabbitmqctl add_user rodanuser DDMALrodan
    (rodan_env)$> sudo rabbitmqctl add_vhost DDMAL
    (rodan_env)$> sudo rabbitmqctl set_permissions -p DDMAL rodanuser ".*" ".*" ".*"

This corresponds to the following default setting in `$RODAN_HOME/rodan/settings_production.py`.

    BROKER_URL = 'amqp://rodanuser:DDMALrodan@localhost:5672/DDMAL'

Which follows the pattern:

    amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST

Copy `$RODAN_HOME/celery_start.sh.example` to `$RODAN_HOME/celery_start.sh`, and modify the path of `VIRTUAL_ENV` to `$RODAN_HOME/rodan_env`.

At this point, executing `./celery_start.sh` should start up Celery while registering all Rodan jobs. If you have `WITH_DIVA=True` in `settings_production.py`, it will raise an error of "cannot find kdu_compress" and you will need to follow [[Diva.js image viewer support]].


# Deployment

### Set up directories and permissions

In a production environment, it is highly recommended to set up a web account like `www-data:www-data` for security. Create a directory that is readable/writable to the `www-data` group, to store all the resource files. Modify `$RODAN_HOME/rodan/settings_production.py`, setting `MEDIA_ROOT` as that directory.

Grant `www-data` the permissions of `$RODAN_HOME`:

    $> sudo chgrp -R www-data $RODAN_HOME

### Install Gunicorn

Copy `gunicorn_start.sh.example` to `gunicorn_start.sh`, and set up `VIRTUAL_ENV` as `$RODAN_HOME/rodan_env`, `DJANGODIR` as `$RODAN_HOME`.

### Configure CORS

CORS functionality allows communication between Rodan and clients that are hosted on other domains. Configuring CORS support on the Rodan server involves configuring Django and your web server.

The configuration variable for `django_cors_headers` must be uncommented in `settings_production.py`.  Only one of these requires changing - `CORS_ORIGIN_WHITELIST`.  The others should be fine with the values in the set in the `settings_production.py.example`.

##### `CORS_ORIGIN_ALLOW_ALL`
Setting this to `True` will add `*` to the response header `Access-Control-Allow-Origin`.  You should probably keep this as `False` and specify allowed origins in `CORS_ORIGIN_WHITELIST`.

##### `CORS_ORIGIN_WHITELIST`
This is a whitelist of origin IPs and/or domains that Django will allow access to.  It is recommended to add entries here instead of setting `CORS_ORIGIN_ALLOW_ALL` to `True`.

##### `CORS_ALLOW_CREDENTIALS`
This tells Django whether to allow credential headers.  Keep this set to `True`.

##### `CORS_EXPOSE_HEADERS`
This tells Django what headers to expose in responses.  The headers `Set-Cookie` and `Vary` are all that is required.


### Configure your web server

The web server needs to be configured to upstream to Gunicorn and provide CORS support. [[Example: nginx configuration]] is a site-specific for nginx on our development server.

Restart the web server to apply changes to the configuration.

### Install supervisor

We use [supervisor](http://supervisord.org/) to register the server and the Celery as system services.

Exit virtual environment by executing: 

    (rodan_env)$> deactivate

Install supervisor:

    $> sudo apt-get install supervisor

Then create configuration files. See [[Example: supervisor configuration]] for an example.

Apply new configuration:

    $> sudo service supervisor restart

Check `sudo supervisorctl` for their statuses.

Now, Rodan should be available.

### Disable DEBUG mode (optional)

Set `DEBUG=False` in `$RODAN_HOME/rodan/settings_production.py`. Also change `ALLOWED_HOSTS` to be the hostname of the server.

### Enable REST framework browsable API in debug mode (optional)

If you are using REST framework browsable API in production environment, you need to manually symlink static files:

    $> cd $RODAN_HOME/rodan/static/
    $> ln -s ../../rodan_env/lib/python2.7/site-packages/rest_framework/static/rest_framework/ rest_framework

# Start Rodan in development mode (optional)

*Note: it is not recommended to run Rodan without any deployment servers in a production environment. You can skip this section if you have followed the deployment section.*

1. Make sure rabbitmq-server is running with <code>rabbitmqctl status</code>; if it's not, running <code>rabbitmq-server</code> will start it.

2. And start Celery first because it will populate the initial Rodan jobs into the database:

    `(rodan_env)$> ./celery_start.sh`

3. Finally, start the server:

    `(rodan_env)$> python manage.py runserver_plus`

4. Open your browser and open `http://localhost:8000` to test your install.
