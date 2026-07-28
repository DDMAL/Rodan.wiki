# Introduction 

This page describes how to run Rodan locally on your own computer

# Starting up Rodan

If this is the first time you install Rodan on your local machine, you need a few extra steps to build some modules.

First, make sure you have installed the following packages with the exact versions as listed below.

```
node: v12.22.12
yarn: 1.22.22
npm: 8.10.0
```
You can consult ChatGPT to find commands for package installation.

Next, you need to do `make remote_jobs`.

Then, you need to modify some files before you can run rodan locally. 
Within the Rodan directory run: 

```shell
cp rodan-client/local-dev/COPYconfiguration rodan-client/config/configuration.json
```

and 

```shell
cp rodan-client/local-dev/CPCONFIGFILE rodan-client/code/src/js/Configuration.js
```

The following command builds/pulls the images and starts every container. **Everything starts automatically** — each container launches its own service on startup, so there are no manual start steps.

```shell
make run
```

Everything comes up on its own — give it a minute or two on first boot (migrations + `collectstatic`). `rodan-main` runs migrations, seeds the admin user, collects static files and starts gunicorn; the `celery`, `py3-celery` and `gpu-celery` workers start their Celery workers; `nginx` serves the app. (If you haven't already, run `make remote_jobs` first so all job packages are present on your machine.)

> **You do not need to run `/run/start` or `/run/start-celery` by hand anymore** — the containers already run them on startup. Running them again just launches a second gunicorn that fails to bind port 8000 (the error goes to `/code/Rodan/gunicorn-error.log`, not your terminal, so it looks like the command "silently exited").

Then point your browser to:

- **http://localhost** — the Rodan-Client web interface (plain HTTP on port 80; you do **not** need to expose `8000:8000`).
- **http://localhost/api** — the Rodan RESTful API.

Log in with the seeded admin account (Rodan logs in by **email**, not username):

- **email:** `admin@rodan2.simssa.ca`
- **password:** `rodan`

(These come from `scripts/local.env` — `ADMIN_EMAIL` / `ADMIN_PASS`.)

All three Celery queues (`celery`, `py3-celery`, `gpu-celery`) start automatically, so whichever queue a job uses is covered. (Which queue a job runs in is declared in the job's settings dictionary, e.g. https://github.com/DDMAL/pil-rodan/blob/a29a183a9815dd54450b6876e3a3a037b76cd93c/to_png.py#L9-L11.)

### Picking up code changes & investigating

`./rodan-main/code` is bind-mounted into the containers, so your local edits are visible inside them. To make a running service pick up code changes, restart that container:

```shell
docker compose restart rodan-main       # reload the API
docker compose restart celery           # reload the Rodan-core worker (or py3-celery / gpu-celery)
```

Get a shell inside a container with `docker compose exec rodan-main bash` (or `celery`, `py3-celery`, `gpu-celery`). Follow logs with `docker compose logs -f rodan-main`. Stop the stack with `make stop` (or `Ctrl+C` in the terminal running `make run`).


### Note for Docker Toolbox Users

Because docker toolbox needs to run virtualbox to virtualize some hardware, Rodan will not be available on http://localhost. Read more about it in [Install Docker for Development](https://github.com/DDMAL/rodan-docker/wiki/Install-Docker-for-Development) if this is your situation.

## Installing and Enabling Jobs

By default not all of the Rodan jobs are installed, but all dependencies for all rodan jobs are. Most jobs only need to be `git clone`d in the `/rodan-main/code/rodan/jobs` folder and uncommented in `/rodan-main/code/rodan/settings.py` under section `1.c`.

For more information on how jobs work in Rodan, please see [[Job Queues|Job-queues]].

## Sending Emails

Rodan sends email notifications using Amazon SES via SMTP. By default, emails are printed to the console. If you wish to test out this feature locally, you will need to set the following variables in the `local.env` file using the credentials found on the [resource page](https://wiki.internal.simssa.ca/wiki/Resources#AWS_Email) in the Wiki. Make sure not to commit these credentials to the repository!

```
###############################################################################
# SMTP Configuration
###############################################################################

EMAIL_HOST=<host>
EMAIL_PORT=<port>
EMAIL_HOST_USER=<username>
EMAIL_HOST_PASSWORD=<password>
```

## Create other accounts locally

1. Run rodan locally
2. Ssh into the rodan-main container by using the command `docker exec -it [rodan-main container ID]` /bin/bash 
> You can get the container ID by using the `docker ps` command and copy and pasting it 
3. cd into the rodan directory, `cd /code/Rodan`
4. Run the manage.py shell, `python3 manage.py shell`
