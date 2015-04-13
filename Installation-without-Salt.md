Prerequisites
--------------

### Assumptions
These instructions assume the following:

* you are setting up a Mac or a linux distribution (Ubuntu in this doc).
* you have `sudo` access to your machine.
* Python has been installed (ideally with the latest version BELOW 3). You may need Python development package installed.

### Notes

If you wish to use PostgreSQL, make sure you have it installed prior to building Rodan.

On Mac:

    $> brew install postgresql

On Ubuntu:

    $> sudo apt-get install postgresql 

You may need postgresql development package for `psycopg2`, the Python binding.

Building Rodan
--------------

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

### Install dependencies

Install all the dependencies.

If you are using PostgreSQL, uncomment the last line of `requirements.txt`, to install `psycopg2`.

    (rodan_env)$> pip install -r requirements.txt

`pip` is a Python program that lets you install Python modules with (relative) ease.  The contents of `requirements.txt` contain all the Python modules we can install using `pip`.

### Write settings file

The Rodan source comes with an example settings file called `settings_production.py.example`.  First, make a copy of this file as `settings_production.py`.

    (rodan_env)$> cp rodan/settings_production.py.example rodan/settings_production.py

You should edit the `rodan/settings_production.py` file to correspond with your environment. For beginning development, the default sqlite3 database settings should be fine; however, you may wish to move to a more complete database system like Postgresql.  sqlite3 settings will look like this:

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

PostgreSQL settings will look like:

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

When prompted, create a superuser.  Make sure to remember your password!

### Setup Celery Queue

You should set up Celery and RabbitMQ as necessary. If you just want the default account information that comes with Rodan, you should set up RabbitMQ like this:

    (rodan_env)$> rabbitmqctl add_user rodanuser DDMALrodan
    (rodan_env)$> rabbitmqctl add_vhost DDMAL
    (rodan_env)$> rabbitmqctl set_permissions -p DDMAL rodanuser ".*" ".*" ".*"

This corresponds to the following default setting in `rodan/settings_production.py`.

    BROKER_URL = 'amqp://rodanuser:DDMALrodan@localhost:5672/DDMAL'

Which follows the pattern:

    amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST

### Install Cappuccino client

The Rodan interface is built using [Cappuccino](http://www.cappuccino-project.org).  You must first follow the instructions for getting and building Cappuccino.  This is usually accomplished by the following, but double-check with the Cappuccino documentation (and make sure to respond `yes` or default to the questions asked):

    (rodan_env)$> cd $HOME
    (rodan_env)$> git clone git://github.com/cappuccino/cappuccino.git
    (rodan_env)$> cd cappuccino
    (rodan_env)$> ./bootstrap.sh

Close and reopen your shell, then runt the install.  Make sure to enter your virtual environment.  (It doesn't really matter for Cappuccino, but we'll need to be in it later.)

    $> cd $HOME
    $> source $RODAN_HOME/rodan_env/bin/activate
    (rodan_env)$> cd cappuccino
    (rodan_env)$> jake install

Again, make sure to READ THE CAPPUCCINO DOCUMENTATION for the most up-to-date build and install instructions.

After Cappuccino is installed, you must link the compiled Frameworks into the Rodan client:

    (rodan_env)$> cd $RODAN_HOME/client
    (rodan_env)$> capp gen -l -f Rodan

This will create symlinks inside of the `Frameworks` folder to the compiled versions of the Cappuccino frameworks.

Next, you must create a symlink between the Rodan client and the Django server. (This is for development; in production, the client interface may be served separately from the Django web application).

    (rodan_env)$> cd $RODAN_HOME/rodan/static
    (rodan_env)$> ln -s ../../client/Rodan .

### Install Gamera

Currently, Rodan comes configured with support for the [Gamera](http://gamera.informatik.hsnr.de) toolkit. You should download the source code and, ensuring you are still within your Rodan virtual environment, run the install.  (We assume that you downloaded the gamera source to `$HOME/gamera`.)

    (rodan_env)$> cd $HOME/gamera

If installing on Mac OSX Mavericks, you may have to do the following if you see a compile error:

    (rodan_env)$> export CFLAGS="-stdlib=libstdc++ -mmacosx-version-min=10.6"

Build then install.

    (rodan_env)$> python setup.py install --nowx

This command installs Gamera without the GUI, since we are only interested in the Gamera image processing modules. Once you have installed this, you can install a number of optional Gamera modules.

* [Musicstaves toolkit](http://gamera.informatik.hsnr.de/addons/musicstaves/) contains a number of functions for working with printed music scores.
* [Document Preprocessing Toolkits](http://github.com/DDMAL/document-preprocessing-toolkit) are four modules that offer some further document processing functionality.
* [Rodan plugins module](http://github.com/DDMAL/rodan_plugins) is a set of Gamera plugins that replace built-in Gamera modules to allow them to operate with input/output, rather than modifying an image in-place.

You will want to download these to your $HOME directory and install each individually. In the case of the [Document Preprocessing Toolkits](http://github.com/DDMAL/document-preprocessing-toolkit), there are four separate modules within the toolkit directory.  Install each individually, making sure to install the `lyric_extraction` toolkit LAST (as it depends on the other three modules), but ignore matlab completely.

Each module needs to know where the Gamera include files exist in order to build, so you will have to define an include path when installing.  For example, when installing the `rodan_plugins', you would do the following:

    (rodan_env)$> cd $HOME/rodan_plugins
    (rodan_env)$> CFLAGS="-I/$HOME/gamera/include" python setup.py install

If compilation fails on Mac OSX Mavericks, try using:

    (rodan_env)$> CFLAGS="-stdlib=libstdc++ -mmacosx-version-min=10.6 -I/$HOME/gamera/include" python setup.py install

which assumes that Gamera was installed in `$HOME/gamera/'.  The install line above should work with all modules.

### LibMEI

Follow the instructions on https://github.com/DDMAL/libmei to download and install the LibMEI suite.

### nib2cib

On Mac, run nib2cib (comes with Cappuccino) on the .cib files in $RODAN_HOME/client/Rodan/Resources. This does not work on Linux; copy the files to a Mac, run the program, and then copy them back.


##Starting the server

Everything should now be installed! Go [[here|Server-Startup]] for instructions on starting the server.