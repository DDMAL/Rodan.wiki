Rodan is a web application built using a RESTful architecture. At present, it consists of two primary components:

* A web application built using Django. This also uses the Celery distributed task queue for performing units of work called "Jobs."
* A client application, written in Objective-J and using the Cappuccino web framework.

The two components are not tightly integrated. The client application can consume and produce messages that are understood by the server application, but the server application is largely standalone and can be operated with any client that conforms to its API.

# Getting Started with the Rodan API

## Common characteristics of the Rodan API

* All resources are identified using plurals for lists, and singular for discrete items. For example, `http://localhost:8000/projects/` will return a list of all projects, while `http://localhost:8000/project/[ID]` will return a single project that matches the given ID.
* All resources are identified using a UUID. This is to reduce the possibility of collisions, as well as make it easier to uniquely identify resources without relying on serial database keys.
* All resources may be browsed at `http://localhost:8000/browse/`
* Four HTTP verbs are used by Rodan: `GET`, `POST`, `PATCH`, `DELETE`. The `PUT` method is not supported in favour of the `PATCH` method, since `PUT` requires a complete (changed) record while `PATCH` simply requires the fields that have been updated.
* Errors are returned to the user in the form of HTTP Status Codes. **DO NOT** return an error message with a non-error code. (i.e., do not return an error with a status code of HTTP 200 OK.)
* At present, the serial form of the data must be JSON-encoded. Content type and Return Type are negotiated via HTTP Headers, _not_ via query parameters. (i.e., you must send a message with an `Accepts: application/json`, and **must not** send a URL with `?format=json` appended to it.
* In general, Django models conform to API resources, but they do not have a 1-to-1 mapping.

## Example Usage

Before getting in to API specifics, let's look at some examples using the `curl` command-line tool.

### Example 1: GETing a list of projects from Rodan.

Command:
```
~|⇒ curl -v -XGET http://localhost:8000/projects/
```

Output:
```
* About to connect() to localhost port 8000 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> GET /projects/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Vary: Accept, Accept-Encoding, Cookie
< Content-Type: application/json
< Allow: HEAD, GET, POST, OPTIONS
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Thu, 18 Apr 2013 18:44:12 GMT
<
* Closing connection #0
{"count": 2, "next": null, "previous": null, "results": [{"url": "http://localhost:8000/project/10ba857ccb16468fb3ef9e553ca30ee5/", "name": "Test Project", "page_count": 17, "workflow_count": 4, "description": null, "creator": "http://localhost:8000/user/1/", "created": "2013-04-16T18:39:41.304Z", "updated": "2013-04-17T20:25:20.884Z"}, {"url": "http://localhost:8000/project/a29b945846ae403898e89fe02bab7156/", "name": "Named Project", "page_count": 5, "workflow_count": 1, "description": null, "creator": "http://localhost:8000/user/1/", "created": "2013-04-17T21:22:29.970Z", "updated": "2013-04-17T21:23:43.884Z"}]}
```

### Example 2: GETting a single project

Command:
```
~|⇒ curl -v -XGET http://localhost:8000/project/a29b945846ae403898e89fe02bab7156/
```

Output:
```
* About to connect() to localhost port 8000 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> GET /project/a29b945846ae403898e89fe02bab7156/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Vary: Accept, Accept-Encoding, Cookie
< Content-Type: application/json
< Allow: HEAD, GET, PATCH, PUT, OPTIONS, DELETE
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Thu, 18 Apr 2013 18:47:49 GMT
<
{"url": "http://localhost:8000/project/a29b945846ae403898e89fe02bab7156/", "name": "Named Project",... (output truncated)...
```

### Example 3: Returning 404 Not Found for unavailable resource

(Relevant headers have been highlighted)

Command:
```
~|⇒ curl -v -XGET http://localhost:8000/project/a29b945846ae403898e89fe02bab7155/
```

Output:
```
* About to connect() to localhost port 8000 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> GET /project/a29b945846ae403898e89fe02bab7155/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
>
* HTTP 1.0, assume close after body
< **HTTP/1.0 404 NOT FOUND**
< Vary: Accept, Cookie
< Content-Type: application/json
< Allow: HEAD, GET, PATCH, PUT, OPTIONS, DELETE
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Thu, 18 Apr 2013 19:37:57 GMT
<
* Closing connection #0
{"detail": "Not found"}
```

### Example 4: Returning 400 Bad Request on invalid input

Command:
```
~|⇒ curl -v -XGET http://localhost:8000/project/123/
```

Output:
```
* About to connect() to localhost port 8000 (#0)
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> GET /project/123/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
>
* HTTP 1.0, assume close after body
< **HTTP/1.0 400 BAD REQUEST**
< Vary: Accept, Cookie
< Content-Type: application/json
< Allow: HEAD, GET, PATCH, PUT, OPTIONS, DELETE
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Thu, 18 Apr 2013 19:40:15 GMT
<
* Closing connection #0
{"message": "You must supply a valid UUID identifier"}
```

