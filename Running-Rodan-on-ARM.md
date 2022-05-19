# Introduction

The primary difference between "default" Rodan and the version that runs on ARM based CPUs (such as the Apple M1 series) is the lack of TensorFlow and other GPU/specific architecture dependent solution support. Alongside disabling the gpu-celery container and GPU dependent jobs, this also limits our ability to use HPC RabbitMQ, causing us to fallback on the non-HPC version. 

## Preparing the Repository 

There are several files that need to be changed for the ARM commands to work. While it would be possible to separate these into another branch, we don't want to split the developers this way -- functionality on all else remains the same. 

First, go to `/rodan-main/code/rodan/settings.py` and comment out all jobs classified under RODAN_GPU_JOBS. You may have to further comment out other jobs depending on the state of the `develop` branch. 

Secondly, go to `/rodan-main/code/rodan/jobs/register_all_jobs.py` and comment out the `register_gpu()` function call inside the `register_all()` function.  

## Getting the Images and Running Them

Contrary to the default version, ARM uses the `arm-compose.yml` file for image specifications. While most images specified there will be pulled automatically once you run `docker-compose` with that specific `.yml` file, we need to build the NGINX container to remove HPC-RabbitMQ. 

`cd` into the root of the Rodan directory and run `make build_arm` after ensuring your Docker service is running. If this results in a Docker error, try the same command in the Makefile after replacing `docker-compose` with `docker compose`. 

Rest of the images will automatically be downloaded from Docker Hub once you run `make run_arm` -- they are the same between both versions. You should be able to run the rest of Rodan (except the gpu-celery container) following the instructions in [Working on Rodan](https://github.com/DDMAL/Rodan/wiki/Working-on-Rodan) page. 