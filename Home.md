**Rodan is a web-based workflow engine**, developed under [the Single Interface for Music Score Searching and Analysis (SIMSSA) project](https://simssa.ca/). It natively provides a suite of software modules for optical music recognition (OMR) and supports custom modules for other tasks.

Rodan is powered by [Python](https://www.python.org/), using [Django](https://www.djangoproject.com/) as its web server, [Celery](http://www.celeryproject.org/) as its distributed task queue, and other supporting software packages. It features:

* Pluggable job packages
* Human-assisted workflow processing
* Distributed workflow processing
* Multi-user design
* RESTful API
* WebSocket messaging
* [Diva.js viewer](https://ddmal.github.io/diva.js/) for high-resolution images

Rodan is set up with [Docker](https://docs.docker.com/get-docker/) to run as a set of containers (though instructions on how to run it as a standalone, uncontainerized app remain).  Rodan itself is a fairly large stack that includes a Django application, two different databases, a distributed processing system, a reverse proxy, and a client for accessing the API. Each of these elements are contained inside docker containers for easier scaling and load distribution. This wiki details both Rodan's core functionality and how the Docker setup works.

### Rodan Roadmap for Developers
#### Install Rodan
* [Working on Rodan](https://github.com/DDMAL/Rodan/wiki/Working-on-Rodan)
* [Running Rodan on ARM](https://github.com/DDMAL/Rodan/wiki/Running-Rodan-on-ARM)
* [Working on Rodan Client](https://github.com/DDMAL/Rodan/wiki/Working-on-Rodan-Client)
#### Development
* [Write a Rodan Job Package](https://github.com/DDMAL/Rodan/wiki/Write-a-Rodan-job-package)
#### Testing
* [Run Unit Tests Locally](https://github.com/DDMAL/Rodan/wiki/Run-Unit-Tests-Locally)
#### Deploy to Staging Server
* [Deploying on Staging](https://github.com/DDMAL/Rodan/wiki/Deploying-on-Staging)
* [Testing New Docker Images](https://github.com/DDMAL/Rodan/wiki/Testing-New-Docker-Images)
#### Deploy to Production Server
* [Deploy on Production](https://github.com/DDMAL/Rodan/wiki/Deploying-on-Production)