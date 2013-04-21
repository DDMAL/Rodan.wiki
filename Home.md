Rodan is a web application built using a RESTful architecture. At present, it consists of two primary components:

* A web application built using Django. This also uses the Celery distributed task queue for performing units of work called "Jobs."
* A client application, written in Objective-J and using the Cappuccino web framework.

The two components are not tightly integrated. The client application can consume and produce messages that are understood by the server application, but the server application is largely standalone and can be operated with any client that conforms to its API.

For more information about the RESTful API design, you should look at [Thoughts on RESTful API Design](http://restful-api-design.readthedocs.org/en/latest/).

* [[Rodan Server REST API documentation|Rodan-Server-API]]
* [[Cappuccino Development Resources|Cappuccino-Development-Resources]]
* [[Introduction to Ratatosk|Introduction-to-Ratatosk]]
* [[Introduction to Rodan's Job Modules|Introduction-To-Job-Modules]]
* [[Introduction to Writing Interactive Job Interfaces|Introduction-To-Interactive-Interfaces]]