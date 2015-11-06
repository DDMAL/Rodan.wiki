Rodan provides a set of RESTful API built upon [Django REST framework](http://www.django-rest-framework.org/). Most endpoints accept JSON as HTTP request body, and return JSON as HTTP response body. In debug mode (`DEBUG=True` in settings), a browsable API is available. The browsable API, powered by Django REST framework, loads the response JSON into the HTML page, wraps HTTP requests (GET, POST, etc.) using forms and buttons, and provides detailed documentation for each view, for example:

[[images/browsable_api_example.png]]

The endpoints are defined in [`urls.py`](https://github.com/DDMAL/Rodan/blob/develop/rodan/urls.py), and are categorized into:

* API root
* Authentication
* List API
* Detail API
* Task queue API
* Interactive RunJob API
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

See also: [Django Rest Framework's Token authentication](http://django-rest-framework.org/api-guide/authentication).

## Session Authentication

Currently the Rodan client web application uses Session authentication. If you are not authenticated, you will be asked to log in to the Rodan web application when you first visit. This will set two cookies, `csrftoken` and `sessionid`. These are persistent in your browsing session. "Logging out" will effectively delete these cookies, and require to re-authenticate on your next visit.

If you are browsing the JSON API in your browser, your session authentication credentials will be used for this. If you attempt to visit a URL and are not authenticated, you will be denied access.
