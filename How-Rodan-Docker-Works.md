A [Docker container image](https://www.docker.com/what-container) is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it: code, runtime, system tools, system libraries, settings. You can think of containers as similar to Virtual Machines, but containers are more lightweight and portable because they virtualize the operating system instead of hardware. Docker services and containers are just **namespaces** and **cgroups**; there is no hardware virtualization.

**Rodan's Docker setup is comprised of these services:**

- `nginx` - a reverse proxy server. It also serves the built web client and proxies the IIP image server at `/fcgi-bin/iipsrv.fcgi`.
- `rodan-main` - the Rodan server providing a REST API (gunicorn + uvicorn worker, ASGI).
- `celery` - the master Celery worker (Rodan core tasks: uploading resources, creating Diva derivatives, dispatching work to the other queues).
- `py3-celery` - the Celery worker for the `Python3` job queue.
- `gpu-celery` - the Celery worker for the `GPU` job queue (TensorFlow / CUDA jobs).
- `postgres` - the PostgreSQL 16 database (with the PL/Python extension).
- `redis` - the backing layer for **Django Channels** (websockets / live result auto-refresh on the web interface).
- `rabbitmq` - the message broker Celery uses to track and distribute jobs.
- `iipsrv` - the IIPImage server that serves Diva.js the JPEG2000 page images.
- [Optional] `rodan-client` - only needed when developing the front end.

Most services have their own `Dockerfile` in this repository; `redis` and `rabbitmq` use official public images. The `docker-compose.yml` file wires them together (dependencies, volumes, networking) into a complete local Rodan installation. In production the same images run on Kubernetes (k3s) — see [k8s/README.md](https://github.com/DDMAL/Rodan/blob/develop/k8s/README.md).
