## Installing Rodan
Clone a copy of the git repository while in <code>/opt/</code>. If done correctly, /opt/rodan/manage.py should be a valid file. Make sure that this clone is recursive; the RodanClient repository should recursively populate into /opt/rodan/client and a few other directories should follow suit.

## RabbitMQ
Rodan uses Celery for performing all image manipulation operations. Celery uses the RabbitMQ back-end for message passing. Visit <code>http://www.rabbitmq.com/download.html</code> for instructions on installation.

## Salt-Minion and various dependencies
* Run <code>sudo apt-get install salt-minion</code> to get the Salt-Minion package.

### Salt configuration
* Make sure that the file <code>/etc/salt/minion</code> exists. If it does not, grab an example configuration file from <code>http://docs.saltstack.com/ref/configuration/examples.html#configuration-examples-minion</code> - more information on the syntax, if you're curious, is available at <code>http://docs.saltstack.com/ref/configuration/minion.html</code>.
* Open <code>/etc/salt/minion</code>, uncomment the "master:" line (about 10th line of the file) and replace it with <code>master: 132.206.14.141</code> or whatever the master's current IP is. I don't forsee it changing, but you can ssh in as the user <code>ddmaluser</code> to check.

### Starting Salt-Minion
* Stop the salt-minion daemon using <code>sudo service salt-minion stop</code>. It's easier to use it in the command line here to monitor output.
* Restart it manually in command-line to get debug statements using <code>sudo salt-minion --log-level=debug</code>.

### Acknowledging the minion and starting the first step
* SSH into the master (account name is <code>ddmaluser</code>, ask someone for the password) and run the following commands:

```
$ sudo salt-key -L
    (this should give you a list of all accepted minions and all unaccepted minions, you should see your machine under unaccepted)
$ sudo salt-key -A
    (this should accept all minions' requests for authentication)
$ sudo salt-key -L
    (note the machine that you just authenticated and make sure it's under "Accepted Keys")
$ sudo salt '(name)' state.sls stepOne
    (where (name) is the name of the minion you want to communicate with, single quotes are needed in the final command)
```
This step takes a little bit.

## Between the Salt files
After stepOne.sls has finished running, you'll see a bunch of (hopefully) green and blue pop up on the master's SSH window with a list titled "Summary" with subheaders "Succeeded" and "Failed." If 0 commands failed, you're good to go. This should be foolproof, but if some failed, send Andrew Horwitz an email and tell him to fix it so you can get work done. 

If none failed, the reason why this is in two chunks is that Salt can not handle interactive bash scripts. There are a few that you need to take care of, but first...

### chown
Salt has to install most of these programs/libraries as root, so right now root owns the entire /opt/ directory. If you're on a shared machine, only change the new directories.
* <code>sudo chown -R ____ /opt</code> to get the entire directory to your personal account (replace ____ with your account name), and the rest of these commands should run fine. The -R (recursive) tag is case-sensitive.

### Cappuccino install
* On the minion, manually run <code>/opt/cappuccino/bootstrap.sh</code> and follow instructions on <code>http://www.cappuccino-project.org/learn/build-source.html</code>. Installing using the default commands should work. 
* Enter <code>NARWHAL_ENGINE=rhino</code> in the command line. This is a known issue with Ubuntu and Cappuccino, but this should solve a few issues you'd otherwise run into with installation.
* Run the <code>source ____</code> command that appears slightly above the NOTE: at the end of bootstrap.sh's execution.

### Django DB prep
* The following commands default to SQLite for database management. If you would rather use a different system (we recommend PostgreSQL), open <code>/opt/rodan/rodan/settings_production.py</code> with your favorite editor and change the SQLite reference under the "DATABASES" heading to what you want.
* On the minion, run:
```
$ source rodan_env/bin/activate
(this turns on the virtual environment you created)
$ python /opt/rodan/manage.py syncdb
(this creates database entries for the default Django applications)
$ python /opt/rodan/manage.py schemamigration --initial rodan
(this creates a specification for the Rodan-specific tables)
$ python /opt/rodan/manage.py migrate rodan
(this imports that specification)
```

##Second Salt script
* On the master, run <code>sudo salt '(name from above)' state.sls stepTwo</code>. This takes a while, usually longer than any other step. Feel free to let it sit overnight; either way, you'll see the same "Summary:Succeeded/Failed" output; if failed is 0, proceed, otherwise frantically email me again and ask me what went wrong. 
* Get a friend with a Mac to run nib2cib on every .xib file in /opt/rodan/client/Rodan/Resources. nib2cib doesn't work on Linux for some reason, and we can't figure out why.
* Everything should be in order now! Proceed on to the [[instructions for starting the server|Server-Startup]].