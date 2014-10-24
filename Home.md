Rodan is a web application built using a RESTful architecture. At present, it consists of two primary components:

* A web application built using Django. This also uses the Celery distributed task queue for performing units of work called "Jobs."
* A client application, written in Objective-J and using the Cappuccino web framework.

The two components are not tightly integrated. The client application can consume and produce messages that are understood by the server application, but the server application is largely standalone and can be operated with any client that conforms to its API.

For more information about RESTful API design, you should look at [Thoughts on RESTful API Design](http://restful-api-design.readthedocs.org/en/latest/).

## Installation instructions

* [[Installation on Mac|Installation-on-Mac]]
* [[Installation on Ubuntu|Installation-on-Ubuntu]]
* [[Installation without Salt|Installation-without-Salt]]
* [[Installing CORS]]
* [[Starting the server|Server-Startup]]

## Server documentation

* [[Rodan Server REST API documentation|Rodan-Server-API]]
* [[Rodan Server Entity Relationship Diagram|Rodan-ERD]]
* [[Introduction to Rodan's Job Modules|Introduction-To-Job-Modules]]
* [[Tests]]

## Client documentation

* [[Cappuccino Development Resources|Cappuccino-Development-Resources]]
* [[Introduction to Ratatosk|Introduction-to-Ratatosk]]
* [[Rodan Client Requirements]]

## Miscellaneous
* [[Salzinnes Demo Requirements]]
* [[Installing Dependencies]]
* [[Classifier Interface]]

## New Workflow Model
* [Specification](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Specification)
* [Examples](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model-Examples)
* [Validation](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---Validation)
* [WorkflowRun Creation](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---WorkflowRun-Creation)
* [WorkflowRun Execution](https://github.com/DDMAL/Rodan/wiki/New-Workflow-Model---WorkflowRun-Execution)