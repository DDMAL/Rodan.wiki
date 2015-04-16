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

Set up Rodan core
-------------------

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

    (rodan_env)$> sudo rabbitmqctl add_user rodanuser DDMALrodan
    (rodan_env)$> sudo rabbitmqctl add_vhost DDMAL
    (rodan_env)$> sudo rabbitmqctl set_permissions -p DDMAL rodanuser ".*" ".*" ".*"

This corresponds to the following default setting in `rodan/settings_production.py`.

    BROKER_URL = 'amqp://rodanuser:DDMALrodan@localhost:5672/DDMAL'

Which follows the pattern:

    amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST


### Deploy with Gunicorn

[TODO]

### Manually start Rodan

*Note: it is not recommended to run Rodan without any deployment servers in a production environment. You can skip this section if you have followed the deployment instructions.*

1. Make sure rabbitmq-server is running with <code>rabbitmqctl status</code>; if it's not, running <code>rabbitmq-server</code> will start it.

2. And start Celery first because it will populate the initial Rodan jobs into the database:

    `(rodan_env)$> ./celery_start.sh`

3. Finally, start the server:

    `(rodan_env)$> python manage.py runserver_plus`

4. Open your browser and open `http://localhost:8000` to test your install.


Set up image processing jobs
--------------------------------------

Rodan is designed to be modular. If you hope to use the image processing jobs, however, several additional dependencies are required.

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

Check out the master branch of https://github.com/DDMAL/libmei to download the LibMEI suite.

At present, LibMEI needs to be customized (i.e., preconfigured) before compiling and installing. Go to MEI Customization Service http://custom.simssa.ca/ , and select "Compiled ODD", "MEI 2013 (v2.1.1)", and "MEI Neumes from MEI 2013", respectively. Download the generated file `mei-Neumes.xml`, and copy it somewhere (referred to as `$MEI_NEUMES_XML`).

Go to `$LIBMEI_SOURCE/tools` and execute:

    (rodan_env)$> python parseschema2.py -o src -l cpp $MEI_NEUMES_XML
    (rodan_env)$> python parseschema2.py -o src -l python $MEI_NEUMES_XML
    (rodan_env)$> mv src/cpp/ ../src/modules/
    (rodan_env)$> mv src/python/* ../python/pymei/Modules/

Then, follow the instructions on https://github.com/DDMAL/libmei/wiki/Compiling-and-Installing to compile and install the customized LibMEI, and follow https://github.com/DDMAL/libmei/wiki/Installing-the-Python-bindings to install the Python bindings (remember to stay in rodan_env).


Diva.js Image Viewer Support
----------------------------

If you are using [Diva.js](https://github.com/DDMAL/diva.js) for viewing images, Rodan needs Graphics Magick and Kakadu to convert images in background, and IIP Server to serve images.

### Graphics Magick

On ubuntu:

    $> sudo apt-get install graphicsmagick-imagemagick-compat

You should check out `convert` command, which should be from graphicsmagick, not imagemagick.

On Mac:

    $> brew install graphicsmagick

And open `rodan/settings_production.py`, modify

    BIN_CONVERT = None

to

    BIN_CONVERT = "/path/to/gm convert"

### Kakadu

If you have Kakadu code, normally it should be good to follow `Compiling_Instructions.txt0` to build the executables.

For DDMAL's virtual machines, here are the changes need to be made for compiler options for Kakadu v7.5 for convenience:

````
/apps/make/Makefile-Linux-x86-64-gcc:
14c14
< #C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
---
> C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
16c16,17
< #C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
---
> C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
> C_OPT += -DKDU_INCLUDE_TIFF
25c26
< SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
---
> #SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
27c28
< AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
---
> #AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
29c30
< LIBS = -lm -lpthread # You may comment out "-lpthreads" if coresys was
---
> LIBS = -lm -lpthread -ltiff # You may comment out "-lpthreads" if coresys was


/coresys/make/Makefile-Linux-x86-64-gcc
15c15
< #C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
---
> C_OPT += -DKDU_NO_SSSE3      # Uncomment if no compiler support for SSSE3
17c17
< #C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
---
> C_OPT += -DKDU_NO_AVX2       # Uncomment if no compiler support for AVX2/FMA
26c26
< SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
---
> #SSSE3FLAGS = -mssse3          # Comment out if no compiler support for SSSE3
28c28
< AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
---
> #AVX2FLAGS = -mavx2 -mfma      # Comment out if no compiler support for AVX2/FMA
````

### IIP Server

[TODO]

