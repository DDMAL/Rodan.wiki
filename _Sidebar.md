#### [[Home]]

## Rodan Docker Setup and Deployment

#### Installation

- [[Install Docker for Deployment]]
- [[Install Docker for Development]]
- [[Install Rodan-Docker]]
- [[How Rodan-Docker Works]]

#### Developing

- [[Repository Structure]]
- [[Working on Rodan]]
- [[Working on Rodan Client]]
- [[Job Queues]]

#### Deployment

- [[Set up Environment Variables]]
- [[Set up SSL with Certbot]]
- [[Set up SSH with GitHub]]
- [[Deploying on Staging]]
- [[Deploying on Production]]
- [[Import Previous Data]]

#### Miscellaneous

- [[Maintenance]]
- [[Attacking the Staging Server]]
- [[Git Submodule Setup]]
- [[Continuous Integration (Nightly Builds)]]

## Rodan Core

#### [[Installation]]
* [[Quick setup: automated script]]
* Manual setup
  * [[Rodan task queue]]
  * [[Rodan database]]
  * [[Rodan resource file server]]
  * [[Rodan worker]]
    * [[Requirements for image processing jobs]]
  * [[Rodan web server]]
    * [[Diva.js image viewer support]]
* [[Start Rodan]]

#### [[Rodan Server API Overview]]
* [[API Root]]
* [[Authentication]]
* [[List API]]
* [[Detail API]]
* [[Task Queue API]]
* [[Interactive RunJob API]]
* [[Admin]]
* [[Websocket API]]

#### Rodan Workflow Model
* [[Workflow ERD]]
  * [Examples](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model-Examples)
* [[Workflow Validation]]
* [[Workflow Execution]]
* [[Subworkflow]]
* [[Workflow ⇔ JSON]]

#### Rodan Job Package System
* [[Write a Rodan Job Package]]
* [[Register Rodan Jobs through migration]]

#### [[Rodan Permission System]]

#### [[Unit Test]]

#### [[Miscellaneous]]
