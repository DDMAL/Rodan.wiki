This page indexes retired documentation. Nothing here has been deleted — each page below still exists at its original URL (so old links, bookmarks, and search results keep working) and carries its own banner explaining what replaced it. This index just keeps them out of the main sidebar. Updated Aug 06, 2026.

## Old Cappuccino/Ratatosk client (pre-2016)

Rodan's original client was built on Cappuccino, with the Ratatosk framework handling client/server interaction. It was replaced by the current `rodan-client` (Backbone/Marionette).

- [[Cappuccino Development Resources|Cappuccino-Development-Resources]]
- [[Introduction to Ratatosk|Introduction-to-Ratatosk]]
- [[Classifier interface|Classifier-interface]]
- [[Rodan client requirements|Rodan-client-requirements]] and its sub-pages: [[Pages|Rodan-Client-Requirements---Pages]], [[Results|Rodan-Client-Requirements---Results]], [[Status|Rodan-Client-Requirements---Status]]

## Pre-Docker / pre-k3s local setup

Rodan used to be installed by hand (native OS packages, compiled image libraries) before the whole stack was containerized. None of this applies to `make run` today.

- [[Installation on Mac|Installation-on-Mac]]
- [[Installation on Ubuntu|Installation-on-Ubuntu]]
- [[Installation without Docker|Installation-without-Docker]]
- [[Install VIPS on Mac OS X|Install-VIPS-on-Mac-OS-X]]
- [[Compiler options for Kakadu v7.5|Compiler-options-for-Kakadu-v7.5]] (superseded by the Grok encoder — see [[Diva.js image viewer support|Diva.js-image-viewer-support]])
- [[Requirements for image processing jobs|Requirements-for-image-processing-jobs]]
- [[Rodan web server|Rodan-web-server]], [[Rodan worker|Rodan-worker]], [[Rodan task queue|Rodan-task-queue]], [[Rodan database|Rodan-database]], [[Rodan resource file server|Rodan-resource-file-server]] — manual-topology architecture docs
- [[Set up with Docker|Set-up-with-Docker]], [[Quick setup: automated script|Quick-setup:-automated-script]], [[Install Docker for Deployment|Install-Docker-for-Deployment]], [[Install Docker for Development|Install-Docker-for-Development]], [[Start Rodan|Start-Rodan]]
- [[Set up SSH with GitHub|Set-up-SSH-with-GitHub]]
- [[Work on Rodan-client UI locally|Work-on-Rodan-client-UI-locally]]
- [[Working on Interactive Classifier|Working-on-Interactive-Classifier]]
- [Running Rodan on ARM [ARCHIVED]](https://github.com/DDMAL/Rodan/wiki/Running-Rodan-on-ARM--%5BARCHIVED%5D) — `make build_arm`/`run_arm` no longer exist in the Makefile

## Pre-k3s deployment & ops (Docker Swarm era)

Production ran on Docker Swarm with DockerHub autobuilds and Fabric deploy scripts. It now runs on Kubernetes (k3s); see [[Deployment]] for the current pointer to `k8s/README.md`.

- [[Deploying on Production|Deploying-on-Production]]
- [[Deploying on Staging|Deploying-on-Staging]]
- [[Production Environment|Production-Environment]]
- [[New Production with Multiple Instances and vGPU|New-Production-with-Multiple-Instances-and-vGPU]]
- [[Maintenance]] (note: the backup cron this page describes has actually been stopped since ~Sep 2024 with no k8s replacement yet — see `k8s/README.md`'s "Notes / gotchas")
- [[Testing New Docker Images|Testing-New-Docker-Images]]
- [[Testing Production Locally|Testing-Production-Locally]]
- [[Continuous Integration (Nightly Builds)|Continuous-Integration-(Nightly-Builds)]]
- [[Set up SSL with Certbot|Set-up-SSL-with-Certbot]]

## Superseded protocol docs

- [[Websocket API|Websocket-API]] — describes the retired `ws4redis` mechanism; Rodan now uses Django Channels 4 (a current rewrite of this page is still needed — see banner)