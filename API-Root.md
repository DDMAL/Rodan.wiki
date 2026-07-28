The API Root `/` returns a JSON object that contains:

* `routes`: lists the URLs to all the endpoints.

````
    "routes": {
        "connections": "http://localhost/api/connections/",
        "resultspackages": "http://localhost/api/resultspackages/",
        "resourcelists": "http://localhost/api/resourcelists/",
        "workflowjobs": "http://localhost/api/workflowjobs/",
        "auth-reset-token": "http://localhost/api/auth/reset-token/",
        "taskqueue-status": "http://localhost/api/taskqueue/status/",
        "auth-change-password": "http://localhost/api/auth/change-password/",
        "workflowruns": "http://localhost/api/workflowruns/",
        ...
````

* `configuration`: provides the versions of Rodan job packages, and other global configurations such as the number of objects in every page.

````
    "configuration": {
        "job_packages": {
            "rodan.jobs.conversion": "1.0.0-alpha",
            "rodan.jobs.gamera": "1.0.0-alpha",
            "rodan.jobs.pil": "1.0.0-alpha"
        },
        "page_length": 20
    }
````

* `version`: provides the version of Rodan core system.

````
    "version": "1.0.0-alpha"
````