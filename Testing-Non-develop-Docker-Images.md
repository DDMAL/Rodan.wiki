# Introduction

This page describes how to build and test your own Rodan docker images without intervening with the nightly builds. 

## Editing Relevant Rodan Files

For testing your docker images the following files will need to be edited: `hooks\build`, `hooks\push`, `rodan-main\dockerfile`, `nginx\dockerfile` (and `nginx\dockerfile.arm` for an M1 machine) and `docker-compose.yml` (`arm-compose.yml` if necessary as well). In each of these files replace all `nightly` tags with a new tag (i.e. `build_fix`) **except for the iipsrv nightly tags**.

In the build and push files the tag variables set at the top of the file will need to be edited to correspond to the new tag. For example, if the testing tag was `build_fix`, lines 13-16 in the build file would be changed to: 
```
RODAN_TAG=build_fix
#`cd rodan-main/code && git describe --tags --always`
RODAN_CLIENT_TAG=build_fix
#`cd rodan-client/code && git describe --tags --always`
RODAN_DOCKER_TAG=build_fix
#`git describe --tags --always`
BUILD_HASH=build_fix
#`git rev-parse --verify HEAD`
```

While it is possible to not edit these two files in this way by pushing a new git tag, this method is simpler and avoids conflict if there is a new production release. 

## Changing the Dockerhub Build Rules

The new branch and tag will be needed to be added to the [rodan repository on dockerhub](https://hub.docker.com/repository/registry-1.docker.io/ddmal/rodan/builds). This can be done by selecting 'Configure Automated Builds', adding your branch as the source and your tag as the docker tag. 
Now every time changes are pushed to the new branch, new images will be built that can be pulled by simply running `make run`. 

_**Before merging to develop it is necessary that all the changes documented in this page are reverted to ensure that develop's images are not affected.**_ 


