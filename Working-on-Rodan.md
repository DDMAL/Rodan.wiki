This page describes how to run Rodan using Rodan-docker locally on your own computer

Prior to working on Rodan, you must make sure the submodules are cloned and initialized in your local copy of the rodan-docker repository. Please refer to **"Git Submodule Setup"** for more information.


# Starting up Rodan

The following command will start up all the containers for each service.

```shell
make run
```

Once all the containers are launched, which should take less than a minute, you can start actually launching the services within each of these containers.

The following commands will run scripts that are non-finishing and must be running for Rodan to work. Run each of these commands in different shells.

You may need to run `make remote_jobs` to ensure all jobs are on your local machine before moving onto the next steps.

To start the Rodan API, run the following two commands in a tab, making sure you start in the same folder where you cloned the repository:

```shell
docker-compose exec rodan-main bash
/run/start
```

The first command `exec`utes the program `bash` inside the container named `rodan` in the local `docker-compose` file, giving you shell access to that container. The second command runs the `/run/start` script, which starts Rodan. If you point your browser to `http://localhost/api`, you should be able to see the Rodan API.

Next you need to start the celery workers. These are all started in a very similar way, and you should do each of them in a new Terminal/Powershell window or tab.

For Rodan core tasks (uploading/creating resources, creating diva, creating master tasks to distribute to the other celery queues, etc.)
```shell
docker-compose exec celery bash
/run/start-celery
```

For Python2 jobs:
```shell
docker-compose exec py2-celery bash
/run/start-celery
```

For Python3 jobs:
```shell
docker-compose exec py3-celery bash
/run/start-celery
```

For GPU jobs:
```shell
docker-compose exec gpu-celery bash
/run/start-celery
```

You don't have to run all three of these if you only want to work on a single job (for example, only a job that uses the Python3 queue). Make sure the correct queue is running for the job(s) you wish to work on _and_ make sure the first (Rodan core) celery is running), otherwise the Rodan job will never complete. Which queue a job runs in is declared in the jobs setting dictionary, for example: https://github.com/DDMAL/pil-rodan/blob/a29a183a9815dd54450b6876e3a3a037b76cd93c/to_png.py#L9-L11.

- Once the `/run/start` and all the `/run/start-celery` for the queues you need have been started, you can point your browser to http://localhost to view the Rodan-Client web interface. 
- Once you make a change to a job's code locally, you do not need to restart the entire process to see the changes reflected in Rodan - you can keep the containers running and just restart Rodan itself in the tab where you ran `docker-compose exec rodan bash` (use `Ctrl+C` to stop Rodan, and then run `/run/start` again). Do the same for each of the Celery queues you have running.
- To view the Rodan RestfulAPI, visit http://localhost/api. The default username is `rodan` with the password `rodan`. If needed, you may observe the log output of the Rodan containers in the terminal window where `make run` is running. When you are finished, quit using `Ctrl+C`.


### Note for Docker Toolbox Users

Because docker toolbox needs to run virtualbox to virtualize some hardware, Rodan will not be available on http://localhost. Read more about it in [Install Docker for Development](https://github.com/DDMAL/rodan-docker/wiki/Install-Docker-for-Development) if this is your situation.

## Installing and Enabling Jobs

By default not all of the Rodan jobs are installed, but all dependencies for all rodan jobs are. Most jobs only need to be `git clone`d in the `rodan-docker/rodan/code/rodan/jobs` folder and uncommented in `rodan-docker/rodan/code/rodan/settings.py` under section `1.c`.

If you want to automatically install all Rodan jobs, there is a Makefile command for that:

```shell
make all_local_jobs
```

For more information on how jobs work in Rodan, please see [[Job Queues|Job-queues]].
