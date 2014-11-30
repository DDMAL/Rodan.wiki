## Common characteristics of the Rodan Server API

* All resources are identified using plurals for lists, and singular for discrete items. For example, `http://localhost:8000/projects/` will return a list of all projects, while `http://localhost:8000/project/[ID]` will return a single project that matches the given ID.
* All resources are identified using a UUID. This is to reduce the possibility of collisions, as well as make it easier to uniquely identify resources without relying on serial database keys.
* APIs can be browsed at `http://localhost:8000/`. In development mode (DEBUG=True), it adopts REST Framework's Browsable API that provides a graphical interface to look up the descriptions of APIs and models.
* Four HTTP verbs are used by Rodan: `GET`, `POST`, `PATCH`, `DELETE`. The `PUT` method is not supported in favour of the `PATCH` method, since `PUT` requires a complete (changed) record while `PATCH` simply requires the fields that have been updated.
* Errors are returned to the user in the form of HTTP Status Codes. **DO NOT** return an error message with a non-error code. (i.e., do not return an error with a status code of HTTP 200 OK.)
* At present, the serial form of the data must be JSON-encoded. Content type and Return Type are negotiated via HTTP Headers, _not_ via query parameters. (i.e., you must send a message with an `Accepts: application/json`, and **must not** send a URL with `?format=json` appended to it.
* Django models conform loosely API resources, but they do not have a 1-to-1 mapping.
* Querying list views returns the result by page.
* You can order your results by most fields. To do that, pass in `ordering=$FIELD_NAME` as a query parameter for ascending order, and `ordering=-$FIELD_NAME` for descending order. Not all fields can be ordered against. If you find a field for which that you need server-side ordering but we don't currently offer it, please raise an issue.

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

**WARNING: the following content may be out-of-date. Please see corresponding Browsable API for latest description.**

All endpoints support the `OPTIONS` and `HEAD` methods. Although the server currently replies with support for the `PUT` method, this should not be used.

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
  * `enabled=true`: Filter the list of available jobs by their enabled/disabled status.
  * `workflowrun=$ID`: Filter the list of available jobs for those associated with the provided Workflow Run ID.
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
  * `test=true`: Sets whether this is a test run or not. (POST only)
  * `page_id=$ID`: If this is a test run, you **must** supply a page ID to test the workflow on. (POST only)
* Methods supported: `GET`, `POST`
* Permissions: Authenticated

### `/workflowrun/$ID/`

Performs operations on a single workflow run instance.

* Supported Query Parameters:
  * `by_page=true`: If true, re-formats the returned workflow run object by returning it based on page-and-results, rather than runjob-and-page.
  * `include_results=true|false`: Sets whether to include the results (per page) for the workflow run (GET only; only checked if `by_page` is present).
* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

Sending a `PATCH` request retries the failed jobs in a workflowrun. It tries its best to have _expected_ behavior. If the settings of the associated workflowjob of a runjob is changed, the new settings are picked up by the runjob. Of course, the jobs that have already succeeded will not be run again, so changing _their_ workflowjob settings have no effect whatsoever. If you add a new page to workflow, that page is taken into the workflowrun and all the workflow jobs are run on it, so if you forgot to add one page to a workflow you can add it later and send the patch request to the workflowrun.

Note that it only tries the workflow starting from the first failed or cancelled job for each page. Under no conditions does it try to rerun a successful job, so for example, if you have already finished segmentation, you do not have to do it again. Also, by default, it will backup all the files of the previous try to MEDIA_ROOT/projects/<project_uuid>/workflowrun_retry_backup. This behavior is controlled by BACKUP_WORKFLOW_RUN_ON_RETRY variable in settings.py

Curl usage:

If you have an authorization token, you can use the following command:

```shell
curl --request PATCH http://localhost:8000/workflowrun/<your_workflowrun_uuid>/ -H "Authorization: Token <your token>" -H "Content-type: application/json" 
```

***

## Run Jobs

### `/runjobs/`

Returns a list of all run jobs. Run Jobs are typically created by the server, so this does not accept `POST` requests.


* Supported Query Parameters:
  * `requires_interaction=true`: Sets whether only those Run Jobs that currently require interaction will be returned or not (GET only).
  * `project=$ID`: Retrieve runjobs belonging to project $ID (GET only).
  * `workflowrun=$ID`: Retrieve runjobs belonging to workflow run $ID (GET only).
  * `page=$ID`: Retrieve runjobs belonging to page $ID (GET only).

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

***

## Classifiers

### `/classifiers/`

Returns a summarised list of all classifiers.  Accepts a POST request with optional XML file upload to create a new classifier.  POST requests will return the newly-created classifier object.  The summarised response does not provide glyph data.  

* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

### `/classifier/$ID`

Performs operations on a single classifier.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

***

## Page Glyphs

### `/pageglyphs/`

Returns a summarized list of all pageglyph sets.  The summarized response does not provide glyph data.  POST is not supported since pageglyphs are created by the server.

* Methods Supported: `GET`
* Permissions: Authenticated

### `/pageglyphs/$ID`

Performs operations on a single set of pageglyphs.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

Performs operations on a single set of pageglyphs.

***

## Glyphs

### `/glyph/$ID`

Performs operations on singular glyphs.  All requests must define either classifier_url or pageglyphs_url in the request body.

* Methods Supported: `GET`, `PATCH`
* Permissions: Authenticated

The PATCH request updates the glyph by editing it in the associated classifier or pageglyphs XML file.  If classifier_url or pageglyphs_url are defined and the glyph is not contained in one of the corresponding files, then the glyph is added to the file.

***

## Results Package

####resultspackage object fields:
* **url**: The url of the resultspackage object.
* **workflow_run_url**: The url of the workflow_run that should be packaged. _**Required** field for `POST`_.
* **name**: The name of the package that will be created. _Read-only_.
* **status**: Current status of processing. _Read-only_. Legend:
  * Scheduled for processing = 0
  * Processing = 1
  * Complete = 2
  * Failed = -1
  * Expired = 8
  * Cancelled = 9
* **percent_completed**: Progress. Integer between 0 and 100. _Read-only_.
* **download_url**: The url from which you can download the package. Only available after **status** becomes 2 (Complete), i.e. the package is successfully created. _Read-only_.
* **page_urls**: The array of _**urls**_ of pages that are used in the package. _**Optional** field for `POST`. Defaults to all pages used in the workflow_run._
* **job_urls**: The array of _**urls**_ of jobs that are used in the package. _**Optional** field for `POST`. Defaults to all jobs used in the workflow_run._
* **creator**: The _**url**_ of the user who created the package. _**Required** field for `POST`_. **Please note that this is a url and not an object**, even though the field name can be misleading. The naming convention is used to preserve consistency with other resources.
* **created**: The time of creation. _Read-only_.
* **updated**: The time of last update. _Read-only_.

### `/resultspackages/`

Returns a list of resultspackages.  Accepts `POST` requests to create new result packages.  A successful `POST` request will return the newly created request package object.  A successful `GET` returns a lit of all request package objects for the provided parameters.

* Supported Query Parameters for `GET`:
  * `creator=$USER_URL`: Url of user for which we should retrieve result packages. _Remember to add the **trailing slash**_.
  * `workflowrun=$WORKFLOWRUN_URL`: Workflow run for which we should retrieve result packages. _Remember to add the **trailing slash**_.

* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

### `/resultspackage/$ID`

Returns resultspackage associated with the $ID.

* Methods Supported: `GET`
* Permissions: Authenticated

## Classifier Setting

### `/classifiersettings/`

Returns a list of all the Classifier Settings.

* Supported Query Parameters for `GET`:
  * `producer=$CLASSIFIER_URL`: Url of classifier that you want to filter against. _Remember to add the **trailing slash**_.
  * `project=$PROJECT_UUID`: UUID of project you want to filter against. UUID is used to retain consistency with resources, where the project is always specified by uuid. This needs to be discussed.

* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

### `/classifiersetting/$ID`

Performs operations on a single Classifier Setting instance.

* Methods Supported: `GET`, `PATCH`, `DELETE`
* Permissions: Authenticated

# Interactive API
Rodan makes available interfaces for interactive jobs.  Each endpoint accepts `GET` and `POST` requests.  An exception is **Neon**, which has its own API (and is discussed elsewhere).

* Supported Query Parameters for `GET`:
  * `runjob=$ID`: `$ID` is the UUID of the associated Run Job.
* Methods Supported: `GET`, `POST`
* Permissions: Authenticated

A `POST` request will send the Run Job UUID along with data specific to each interactive job.

### `/barlinecorrection/`
TODO

* `POST` data parameters:

### `/binarise/`
Returns the Simple Binarization interface.  Accepts `POST` requests to submit a binarization threshold value for the associated Run Job.

* `POST` data parameters:
  * `threshold`:

### `/crop/`

### `/despeckle/`

### `/luminance/`

### `/poly_mask/`

### `/rotate/`

### `/segment/`