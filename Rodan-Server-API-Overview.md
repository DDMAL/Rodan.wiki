Rodan provides a set of RESTful API built upon [Django REST framework](http://www.django-rest-framework.org/). Most endpoints accept JSON as HTTP request body, and return JSON as HTTP response body. In debug mode (`DEBUG=True` in settings), a browsable API is available. The browsable API, powered by Django REST framework, loads the response JSON into the HTML page, wraps HTTP requests (GET, POST, etc.) using forms and buttons, and provides detailed documentation for each view, for example:

[[images/browsable_api_example.png]]

The endpoints are defined in [`urls.py`](https://github.com/DDMAL/Rodan/blob/develop/rodan/urls.py), and are categorized into:

* API root
* Authentication
* List API
* Detail API
* Task queue API
* Interactive RunJob API
* Admin
* Websocket API

The conventions in Rodan include:

* List API uses plurals and detail API uses singulars. For example, `http://localhost:8000/projects/` will return a list of all projects, while `http://localhost:8000/project/[ID]` will return a single project that matches the given ID.
* The IDs are formatted in UUIDs like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. This is to reduce the possibility of collisions, as well as make it easier to uniquely identify resources without relying on serial database keys.
* 5 HTTP verbs are used by Rodan: `GET`, `POST`, `PATCH`, `DELETE`, and `OPTIONS`. The `PUT` method is not supported in favour of the `PATCH` method, since `PUT` requires a complete (changed) record while `PATCH` simply requires the fields that have been updated.
* Errors are returned to the user in the form of HTTP Status Codes. **DO NOT** return an error message with a non-error code. (i.e., do not return an error with a status code of HTTP 200 OK.)
* Content type and return type are negotiated via HTTP Headers (`Accept: application/json`) or query parameters (appending `?format=json` to the URL).
* List API returns the result by page.
* You can order your results by most fields. To do that, pass in `ordering=$FIELD_NAME` as a query parameter for ascending order, and `ordering=-$FIELD_NAME` for descending order. Not all fields can be ordered against. If you find a field for which that you need server-side ordering but we don't currently offer it, please raise an issue.

Some [[examples|Examples]] of the Rodan REST API.
