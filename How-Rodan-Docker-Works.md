A [Docker container image](https://www.docker.com/what-container) is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it: code, runtime, system tools, system libraries, settings. You can think of containers as similar to Virtual Machines, but containers are more lightweight and portable because they virtualize the operating system instead of hardware. Docker services and containers are just **namespaces** and **cgroups**; there is no hardware virtualization.

**Rodan's Docker setup is comprised of 10 (11) services:**

1. `nginx` - a reverse proxy server. It also serves the minified version of the web viewer when not working on the frontend.
2. `rodan` - the Rodan server providing a REST API.
3-6. `celery` - the Rodan asynchronous task runner. There are different celery services for each queue (Python2, Python3, GPU, and a master Celery that handles basic Rodan tasks like uploading resources and saving workflows)
7. `postgres-plpython` - the PostgreSQL database used by the Rodan server, with the Python extensions installed and custom backup functions.
8. `redis` - a key-value database used by the Rodan server to manage websocket connections. It is used to auto-refresh results on the web interface.
9. `rabbitmq` - a message queue to track jobs for `celery`, a Python library used by Rodan for job management.
10. `hpc-rabbitmq` - a message queue to track jobs running on Compute Canada's HPC (the massive GPU pool).
11. [Optional] `rodan-client` - web viewer, for developing the Rodan-Client front end

`nginx`, `rodan`, `rodan-client` and `postgres-plpython` each have a `Dockerfile` in this repository. Dockerfiles are basically lists of commands that define how to set up a Docker image (which can then be launched as a Docker container). For `redis` and `rabbitmq` we use existing public images from Docker Hub maintained by the organizations that maintain those software projects. The `docker-compose.yml` file specifies the dependencies between the container images - which ones need to be running so that other ones run properly - and combines them to define a complete Rodan installation.

## Important details
- `rodan-client` is a public repository on GitHub and Docker Hub, but `rodan-docker` repository on GitHub and the `rodan` docker image on Docker Hub **are private for a reason**. The source-code of the commercial software Kakadu are in these repositories. **DO NOT UNDER ANY CIRCUMSTANCES MAKE THOSE REPOSITORIES PUBLIC**.

- The `nginx` image is public on docker hub. Do not push the production version of the `nginx` image to docker hub without updating the `rodan-client` and `rodan` images first because the Nginx image is built using things built from rodan and rodan-client.
