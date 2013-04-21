Rodan is a web application built using a RESTful architecture. At present, it consists of two primary components:

* A web application built using Django. This also uses the Celery distributed task queue for performing units of work called "Jobs."
* A [[client application|client]], written in Objective-J and using the Cappuccino web framework.

The two components are not tightly integrated. The client application can consume and produce messages that are understood by the server application, but the server application is largely standalone and can be operated with any client that conforms to its API.

For more information about the RESTful API design, you should look at [Thoughts on RESTful API Design](http://restful-api-design.readthedocs.org/en/latest/).

# Getting Started with the Rodan Server API

## Common characteristics of the Rodan Server API

* All resources are identified using plurals for lists, and singular for discrete items. For example, `http://localhost:8000/projects/` will return a list of all projects, while `http://localhost:8000/project/[ID]` will return a single project that matches the given ID.
* All resources are identified using a UUID. This is to reduce the possibility of collisions, as well as make it easier to uniquely identify resources without relying on serial database keys.
* All resources may be browsed at `http://localhost:8000/browse/`
* Four HTTP verbs are used by Rodan: `GET`, `POST`, `PATCH`, `DELETE`. The `PUT` method is not supported in favour of the `PATCH` method, since `PUT` requires a complete (changed) record while `PATCH` simply requires the fields that have been updated.
* Errors are returned to the user in the form of HTTP Status Codes. **DO NOT** return an error message with a non-error code. (i.e., do not return an error with a status code of HTTP 200 OK.)
* At present, the serial form of the data must be JSON-encoded. Content type and Return Type are negotiated via HTTP Headers, _not_ via query parameters. (i.e., you must send a message with an `Accepts: application/json`, and **must not** send a URL with `?format=json` appended to it.
* Django models conform loosely API resources, but they do not have a 1-to-1 mapping.

Some [[examples|Examples]] of the Rodan REST API.

# Authentication

Rodan implements two types of server authentication: Session-based and Token-based. Session-based authentication is most appropriate for browsers, where the session information is stored as a cookie. Token-based is useful for scripted and non-browser-based interaction.

## Token Authentication

A token is created when your user account is created. To retrieve your token, you can send a request to the Rodan server with your username and password:

```shell
curl -v -XPOST -d username=$USERNAME -d password=$PASSWORD http://localhost:8000/auth/token/
```

This will respond with:

```shell
{"token": "655aff7dc865866fc9bd9e7fafb32bfeb484365a"}
```

This may then be used for requests to the Rodan server via the `Authorization` header:

```shell
curl -XGET -H "Authorization: Token 655aff7dc865866fc9bd9e7fafb32bfeb484365a" http://localhost:8000/projects/
```

See also: [Django Rest Framework's Token authentication](http://django-rest-framework.org/api-guide/authentication.html).

## Session Authentication

Currently the Rodan client web application uses Session authentication. If you are not authenticated, you will be asked to log in to the Rodan web application when you first visit. This will set two cookies, `crsftoken` and `sessionid`. These are persistent in your browsing session. "Logging out" will effectively delete these cookies, and require to re-authenticate on your next visit.

If you are browsing the JSON API in your browser, your session authentication credentials will be used for this. If you attempt to visit a URL and are not authenticated, you will be denied access.

# Resources

The endpoints for RESTful queries. All endpoints support the `OPTIONS` and `HEAD` methods. Although the server currently replies with support for the `PUT` method, this should not be used.

## Projects

### `/projects/`

Returns a list of projects that the user has permissions to view. Accepts a `POST` request with a data body to create a new project. `POST` requests will return the newly-created project object.

* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

### `/project/$ID/`

Performs operations on a single project instance.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Workflows

### `/workflows/`

Returns a list of all workflows.  Accepts a `POST` request with a data body to create a new workflow. `POST` requests will return the newly-created workflow object.

* Supported Query Parameters: 
  * `project=$ID`: Retrieve workflows belonging to project $ID.
* Methods supported: `GET`, `POST`
* Permissions: Authenticated

**Example:**

This returns only the workflows associated with the supplied project ID.

```shell
curl -XGET http://localhost:8000/workflows/?project=201e13914eb14e1ba08c7e55b3b15bdc
```

### `/workflow/$ID/`

Performs operations on a single workflow instance.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Jobs

### `/jobs/`

Returns a list of all workflows. Does not accept `POST` requests, since Jobs should be defined and loaded server-side.

* Supported Query Parameters:
  * `enabled=true|false`: Filter the list of available jobs by their enabled/disabled status.
* Methods Supported: `GET`
* Permissions: Read-only (public)

### `/job/$ID/`

Returns a single instance of a Job. Read-only.

* Methods Supported: `GET`
* Permissions: Read-only (public)

***

## Pages

### `/pages/`

Returns a list of all pages.  Accepts a `POST` request with a data body to create a new page. `POST` requests will return the newly-created workflow object. Page image data should be sent with the `Content-type: multipart/form-data` header.

* Supported Query Parameters:
  * `project=$ID`: Retrieve pages belonging to project $ID
* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

### `/page/$ID/`

Performs operations on a single page instance.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Workflow Jobs

### `/workflowjobs/`

Returns a list of all workflows jobs.  Accepts a `POST` request with a data body to create a new workflow job. `POST` requests will return the newly-created workflow job object.

* Supported Query Parameters: 
  * `workflow=$ID`: Retrieve workflow jobs belonging to workflow $ID.
* Methods supported: `GET`, `POST`
* Permissions: Authenticated

### `/workflowjob/$ID/`

Performs operations on a single workflow job instance.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Workflow Runs

### `/workflowruns/`

Returns a list of all workflows runs.  Accepts a `POST` request with a data body to create a new workflow run. `POST` requests will return the newly-created workflow run object.

Creating a new `WorkflowRun` resource starts the workflow. When a `WorkflowRun` instance is created, Rodan will cycle through all the pages attached to the workflow, and apply all of the WorkflowJobs assigned to this workflow to each page. Each WorkflowJob is converted to a RunJob instance and the run is stored in the database.

This method also supports running a workflow in "Test" mode (see Supported Query Parameters below). Running a workflow in test mode requires a single page ID to operate on. 

Each non-test run of a workflow will increase the `runs` value on the Workflow model. 

* Supported Query Parameters:
  * `workflow=$ID`: Retrieves all runs for workflow $ID. (GET only)
  * `run=int`: Retrieves a single run for a workflow. Most useful if combined with the `workflow` parameter. (GET only)
  * `test=true|false`: Sets whether this is a test run or not. (POST only)
  * `page_id=$ID`: If this is a test run, you **must** supply a page ID to test the workflow on. (POST only)
* Methods supported: `GET`, `POST`
* Permissions: Authenticated

### `/workflowrun/$ID/`

Performs operations on a single workflow run instance.

* Supported Query Parameters:
  * `by_page=true|false`: If true, re-formats the returned workflow run object by returning it based on page-and-results, rather than runjob-and-page.
* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Run Jobs

### `/runjobs/`

Returns a list of all run jobs. Run Jobs are typically created by the server, so this does not accept `POST` requests.

* Methods Supported: `GET`
* Permissions: Authenticated

### `/runjob/$ID/`

Performs operations on a single Run Job instance. Does not support the `DELETE` method.

* Methods Supported: `GET`, `PATCH`
* Permissions: Authenticated

***

## Users

### `/users/`

Returns a list of users. Accepts `POST` requests to create new users. A successful `POST` request will return the newly created user object.

* Methods Supported: `GET`, `POST`
* Permissions: Administrator Only

### `/user/$ID/`

Performs operations on a single user record.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Administrator Only
