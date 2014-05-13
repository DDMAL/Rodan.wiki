Prerequisites
--------------

### Assumptions
These instructions assume the following:

* you have **sudo** access to your machine
* Python has been installed (ideally with the latest version BELOW 3).

### Notes

* If you are using a Mac and wish to use PostgreSQL, make sure you have it installed prior to building Rodan.

    $> brew install postgresql
    $> git clone --recursive https://github.com/DDMAL/Rodan.git

Building Rodan
--------------

### Get the Rodan source
You should check out the latest version from GitHub.  Make sure to do a recursive clone. 

    $> git clone --recursive https://github.com/DDMAL/Rodan.git

In these instructions, $RODAN_HOME is the directory where you have checked out the Rodan source code.

### Install RabbitMQ

Rodan uses [Celery](http://www.celeryproject.org) for performing all image manipulation operations. Celery uses the RabbitMQ back-end for message passing. You should follow the [instructions for installing RabbitMQ on your machine](http://www.rabbitmq.com/download.html).

### Create a Python virtual environment

We're using [virtualenv](http://www.virtualenv.org/en/latest/) to manage the server environment.  (A virtual environment allows you to have multiple Python "environments" on the same machine.  For more info, visit the [virtualenv homepage](http://virtualenv.readthedocs.org/en/latest/)).

    $> sudo pip install virtualenv

Create a virtual environment.

    $> cd $RODAN_HOME
    $> virtualenv --no-site-packages rodan_env

We just created a virtual environment - **rodan_env** is the directory in which all our Python modules we install will reside (but not our source).  The parameter **--no-site-packages** means that we did not wish to install anything at this time (but we will in a moment). 

### Activate virtual environment

Activate your virtual environment.

    $> source rodan_env/bin/activate

Note that your prompt looks like the following:
    
    (rodan_env)$>

### Install dependencies

Install all the dependencies.

    $> pip install -r requirements.txt

Note: You may receive a message like this:

    $> Downloading/unpacking background-estimation==2.2.0pre2 (from -r requirements.txt (line 12))
    $>   Could not find any downloads that satisfy the requirement background-estimation==2.2.0pre2 (from -r requirements.txt (line 12))
    $> No distributions at all found for background-estimation==2.2.0pre2 (from -r requirements.txt (line 12))
    $> Storing complete log in /Users/$YOUR_HOME/.pip/pip.log

PIP was not able to install a package because it does not know from where to download it.  To bypass the installation of this requirement, edit `$RODAN_HOME/requirements.txt` and comment out (`#`) the line with the requirement and rerun the PIP install.  This may happen for multiple packages.

When this installs successfully, you should edit the `$RODAN_HOME/rodan/settings_production.py` file to correspond with your environment. For beginning development, the default sqlite3 database settings should be fine; however, you may wish to move to a more complete database system like Postgresql.  sqlite3 settings will look like this:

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

Once you have verified your settings, you can sync the Rodan models with the database. Since we are using the [South](http://south.aeracode.org) module for migrations, this is slightly different than "regular" Django.  From $RODAN_HOME:

    $> python manage.py makemigrations
    $> python manage.py migrate

### Celery Queue

You should set up Celery and RabbitMQ as necessary. If you just want the default account information that comes with Rodan, you should set up RabbitMQ like this:

    $> rabbitmqctl add_user rodanuser DDMALrodan
    $> rabbitmqctl add_vhost DDMAL
    $> rabbitmqctl set_permissions -p DDMAL rodanuser ".*" ".*" ".*"

This corresponds to the following default setting in `settings_production.py`.

    BROKER_URL = 'amqp://rodanuser:DDMALrodan@localhost:5672/DDMAL'

Which follows the pattern:

    amqp://$USER:$PASSWORD@$HOST:$PORT/$VHOST

### Cappuccino client

The Rodan interface is built using [Cappuccino](http://www.cappuccino-project.org).  You must first follow the instructions for getting and building Cappuccino.  This is usually accomplished by the following, but double-check with the Cappuccino documentation:

    $> git clone git://github.com/cappuccino/cappuccino.git
    $> cd cappuccino
    $> ./bootstrap.sh
    $> jake install

Again, make sure to READ THE CAPPUCCINO DOCUMENTATION for the most up-to-date build and install instructions.

After Cappuccino is installed, you must link the compiled Frameworks into the Rodan client:

    $> cd $RODAN_HOME/client
    $> capp gen -l -f Rodan

This will create symlinks inside of the `Frameworks` folder to the compiled versions of the Cappuccino frameworks.

Next, you must create a symlink between the Rodan client and the Django server. (This is for development; in production, the client interface may be served separately from the Django web application).

    $> cd $RODAN_HOME/rodan/static
    $> ln -s ../../client/Rodan .

### Gamera

Currently, Rodan comes configured with support for the [Gamera](http://gamera.informatik.hsnr.de) toolkit. You should download the source code and, ensuring you are still within your Rodan virtual environment, install it with the following command:

    $> python setup.py install --nowx

This command installs Gamera without the GUI, since we are only interested in the Gamera image processing modules. Once you have installed this, you can install a number of optional Gamera modules:

#### The Musicstaves toolkit

The [Musicstaves toolkit](http://gamera.informatik.hsnr.de/addons/musicstaves/) contains a number of functions for working with printed music scores. To install it you will need to download it and install it within your Rodan virtualenv. If you get an error about a missing header file, you will need to add a CFLAGS option to your installation command that contains a reference to the `includes` folder in your Gamera source. Thus, you might install it like this:

    $> cd $MUSICSTAVES_DOWNLOAD_LOCATION
    $> CFLAGS="-I/path/to/gamera/gamera/includes" python setup.py install

#### Document Preprocessing Toolkits

These are four modules that offer some further document processing functionality. [Check out the code](http://github.com/DDMAL/document-preprocessing-toolkit), and then install each of the four modules individually. You will also likely need to install using the CFLAGS option demonstrated above. You should also make sure you install the `lyric_extraction` module last, since it depends on functions in other modules.

#### Rodan plugins

Finally, you should install the [Rodan plugins module](http://github.com/DDMAL/rodan_plugins), a set of Gamera plugins that replace built-in Gamera modules to allow them to operate with input/output, rather than modifying an image in-place. Install this in the same way as the previous modules.

### PyBagIt

The pybagit module is needed for packaging results. Clone it from https://github.com/ahankinson/pybagit to somewhere and run python setup.py install. Make sure you're in the rodan virtual environment.

    $> git clone https://github.com/ahankinson/pybagit
    $> cd pybagit
    $> python setup.py install


### LibMEI

Follow the instructions on https://github.com/DDMAL/libmei to download and install the LibMEI suite.


### nib2cib

On Mac, run nib2cib (comes with Cappuccino) on the .cib files in $RODAN_HOME/client/Rodan/Resources. This does not work on Linux; copy the files to a Mac, run the program, and then copy them back.


##Starting the server

Everything should now be installed! Go [[here|Server-Startup]] for instructions on starting the server.