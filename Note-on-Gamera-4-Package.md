## Background

[Gamera-4](https://github.com/hsnr-gamera/gamera-4) is a framework for building document analysis applications. Rodan uses Gamera for multiple document analyses, such as binarization jobs, connected components analysis, image conversion jobs, and staff finding jobs. 

Before Summer 2022, Rodan used [Gamera 3](https://github.com/hsnr-gamera/gamera-3) from our own [fork](https://github.com/DDMAL/gamera_rodan) which only supported Python2 and has been deprecated. Since the migration in July 2022, we have moved to Gamera 4 for Python3, which contained several bugs and issues that were specific to our jobs. 

We then decided to fix and install Gamera-4 from our own fork [ddmal/gamera4-rodan](https://github.com/DDMAL/gamera4-rodan). For more information on the differences between our fork and the official Gamera-4 repository, visit this [page](https://github.com/DDMAL/gamera4-rodan/wiki/Differences-with-the-official-package)

## Installation on Rodan
`Rodan/python3-celery/Dockerfile` specifies the Gamera image used (`FROM ddmal/gamera4:[tag] AS gamera`). For more information on how to build and manage the image and tags, refer to this [page](https://github.com/DDMAL/gamera4-rodan/wiki/Docker-builds-and-Github-Actions).

## Miyao Staff Finding

## Resource Types