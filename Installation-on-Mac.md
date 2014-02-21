## Salt-Minion and various dependencies.
* Follow http://docs.saltstack.com/topics/installation/osx.html. 

** We recommend using python and zmq installed via homebrew so that your account owns all the files involved.
* Install dependencies and run <code>pip install salt</code> to get both the Salt-Master and Salt-Minion packages. You will not need Salt-Master, but there's no way to only install minion.

2) On both OSes: 
-Make sure that the file (/etc/salt/minion) exists. If it does not, grab an example configuration file from (http://docs.saltstack.com/ref/configuration/minion.html).
-Open /etc/salt/minion, uncomment the "master:" line (about 10th line of the file) and replace it with (master: 132.206.14.141) or whatever the master's IP is. I don't forsee it changing, but you can ssh in as the user (ddmaluser) to check.

3) On Ubuntu:
-Stop the salt-minion daemon using (sudo service salt-minion stop).
-Restart it manually in command-line to get debug statements using (sudo salt-minion --log-level=debug).

On Mac:
-Enter (sudo salt-minion --log-level=debug) in the command line to get debug statements.

Starting the salt-minion with the master IP in its conf file will immediately send an authentication request to the master to let it know that a new machine is listening.

4) SSH into the master and run the following commands:
	# sudo salt-key -A
		(this should accept all minions' requests for authentication)
	# sudo salt-key -L
		(note the machine that you just authenticated and make sure it's under "Accepted Keys")
	# sudo salt '(name)' state.sls stepOne
		(where (name) is the name of the minion you want to send, single quotes are needed in the final command)

4.5) Grab a coffee. This step takes a bit on Linux, and you won't see much happen until a window pops up on the master saying the job is completed. Keep half an eye on the salt-minion output while this happens - it'll move in non-repetitive ways as long as it's working.

5) After this has finished running, you'll see a bunch of (hopefully) green and blue pop up on the master's SSH window with a list titled "Summary" with subheaders "Succeeded" and "Failed." If 0 commands failed, you're good to go. This should be foolproof, but if some failed, send Andrew Horwitz an email and tell him to fix it so you can get work done. 

Assuming I built that script correctly and everything succeeded, on the minion (machine you're running everything on), manually run (/opt/cappuccino/bootstrap.sh) and follow instructions on (http://www.cappuccino-project.org/learn/build-source.html). Installing using the default commands usually works. It will give you a (source ____) command to run slightly above the NOTE: at the end of execution. Run that.

On Ubuntu, run the command (NARWHAL_ENGINE=rhino) on the minion after the script run above completes.. This is a known issue with Ubuntu and Cappuccino, but this should solve a few issues you'd otherwise run into with installation.

6) This step's a bit odd. Salt has to install most stuff as sudo, especially on Ubuntu, so right now the entire /opt/ directory is owned by root. At this point, sudo chown -R the entire /opt/ directory (-R is recursive, make sure it's capitalized) to your personal account, and the rest of these commands should run fine.

7) On Mac only (Linux can skip this as it's already done), create a virtual environment named rodan_env at ($RODAN_HOME/rodan_env/bin/activate). This can be done by executing the command (virtualenv rodan_env), activating the virtualenvironment with (source rodan_env/bin/activate), then calling (pip install -r ../requirements.txt) from the folder ($RODAN_HOME/Rodan). You may need to (pip install virtualenv) before doing this. This will take a bit.

8) On the minion, on both OS families, run:
	#source rodan_env/bin/activate;
		(this turns on the virtual environment we created and changes the location of your default command-line python tools so you can use Django)
	#python /opt/Rodan/manage.py syncdb;
	#python /opt/Rodan/manage.py migrate;
		(these two commands create and initialize the database. this defaults to sqlite; if you want something else, edit the (/opt/Rodan/rodan/settings_production.py) file under the "DATABASES" heading to what you want - should be decently obvious how, and MySQL does work)

9) On the master, run (sudo salt '(name from above)' state.sls stepTwo). If you thought step 4 took a while, you have no idea. This will be an hour or so - feel free to let it sit overnight, or do what you did for 4.5 and keep half an eye on the salt-minion to make sure everything's running. You'll see the same "Summary:Succeeded/Failed" output; if failed is 0, proceed, otherwise frantically email me again and ask me what went wrong. 

10) On Mac:
-Go to (/opt/Rodan/client/Rodan/Resources/) and run (nib2cib *.xib). This transfers all the XCode Objective-C .xib layout files to Objective-J (.cib) files.

On Ubuntu:
-Get someone with a Mac to do the above. Seriously. It doesn't work on Linux and we can't figure out why. Sorry.

nib2cib the files and tell people to do it manually