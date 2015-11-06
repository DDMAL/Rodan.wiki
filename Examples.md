Note: these examples here do not include authentication. Please see [[authentication]] for more information.

## Example Usage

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
~|⇒ curl -v -XGET http://localhost:8000/project/a29b945846ae403898e89fe02bab7155/  (This is a non-existent project ID)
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
~|⇒ curl -v -XGET http://localhost:8000/project/123/    (This project ID is not a UUID)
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

### Example 5: Using POST to create a new project

Command:
```
~|⇒ curl -v -XPOST -H "Content-type: application/json" -d '{"created": null, "creator": "/user/1/", "description": null, "name": "Untitled Project", "page_count": null, "updated": null, "url": null, "workflow_count": null}' http://localhost:8000/projects/
```

Output
```
* About to connect() to localhost port 8000 (#0)
*   Trying ::1...
* Connection refused
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> POST /projects/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
> Content-type: application/json
> Content-Length: 163
>
* upload completely sent off: 163 out of 163 bytes
* HTTP 1.0, assume close after body
< HTTP/1.0 201 CREATED
< Vary: Accept, Accept-Encoding, Cookie
< Content-Type: application/json
< Location: http://localhost:8000/project/4875d53eb4d04d37a0c7e189633c341e/
< Allow: HEAD, GET, POST, OPTIONS
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Sat, 20 Apr 2013 15:27:42 GMT
<
* Closing connection #0
{"url": "http://localhost:8000/project/4875d53eb4d04d37a0c7e189633c341e/", "name": "Untitled Project", "page_count": 0, "workflow_count": 0, "description": null, "creator": "http://localhost:8000/user/1/", "created": "2013-04-20T15:27:42.763Z", "updated": "2013-04-20T15:27:42.763Z"}
```

### Example 6: PATCH to update an existing project

Command:
```
~|⇒ curl -v -XPATCH -H "Content-type: application/json" -d '{"name": "My Great Project"}' http://localhost:8000/project/4875d53eb4d04d37a0c7e189633c341e/
```

Output:
```
* About to connect() to localhost port 8000 (#0)
*   Trying ::1...
* Connection refused
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> PATCH /project/4875d53eb4d04d37a0c7e189633c341e/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
> Content-type: application/json
> Content-Length: 28
>
* upload completely sent off: 28 out of 28 bytes
* HTTP 1.0, assume close after body
< HTTP/1.0 200 OK
< Vary: Accept, Cookie
< Content-Type: application/json
< Allow: HEAD, GET, PATCH, PUT, OPTIONS, DELETE
< Connection: close
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Sat, 20 Apr 2013 15:30:46 GMT
<
* Closing connection #0
{"url": "http://localhost:8000/project/4875d53eb4d04d37a0c7e189633c341e/", "name": "My Great Project", "description": null, "creator": "http://localhost:8000/user/1/", "pages": [], "workflows": []}
```

### Example 7: DELETE an existing project

Notice in this example the return code of `204 NO CONTENT`. No message is returned because:

```
The 204 response MUST NOT include a message-body, and thus is always terminated by the first empty line after the header fields.
```
http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html

Command:
```
~|⇒ curl -v -XDELETE http://localhost:8000/project/4875d53eb4d04d37a0c7e189633c341e/
```

```
* About to connect() to localhost port 8000 (#0)
*   Trying ::1...
* Connection refused
*   Trying 127.0.0.1...
* connected
* Connected to localhost (127.0.0.1) port 8000 (#0)
> DELETE /project/4875d53eb4d04d37a0c7e189633c341e/ HTTP/1.1
> User-Agent: curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8r zlib/1.2.5
> Host: localhost:8000
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 204 NO CONTENT
< Vary: Accept, Cookie
< Content-Length: 0
< Content-Type: application/json
< Allow: HEAD, GET, PATCH, PUT, OPTIONS, DELETE
< Server: Werkzeug/0.8.3 Python/2.7.3
< Date: Sat, 20 Apr 2013 15:32:48 GMT
<
* Closing connection #0
```