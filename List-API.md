List API uses plural nouns such as `http://localhost:8000/projects/`, and support 3 HTTP verbs: `GET`, `POST`, and `OPTIONS`.

* `GET`: returns a page of objects. It supports ordering and filtering.
* `POST`: creates a new object. It is only enabled if the user has permission to create a new object in this category. It validates the provided fields, and it returns 201 (CREATED) if the validation passes, or 400 (BAD REQUEST) if the validation fails.
* `OPTIONS`: returns possible parameters for `GET` and `POST`.

#### Pagination

The `GET` request performs pagination by default, and results in following format:

````
{
    "count": [Integer],
    "next": [URL],
    "previous": [URL],
    "current_page": [Integer],
    "total_pages": [Integer],
    "results": [List of objects]
}
````

* `count`: the total number of objects.
* `next` and `previous`: the URL to the next or previous page. They could be `null` if current page is the first or last page.
* `current_page`: the current page number.
* `total_pages`: the number of pages in total.
* `results`: the actual objects. The number is in Rodan global settings and is provided in [[API root]].

#### Ordering and filtering

Ordering and filtering are applied by appending query parameters in `GET` request. Passing in `ordering=$FIELD_NAME` will apply an ascending order to all the results, and `ordering=-$FIELD_NAME` a descending order. For filtering, passing in `$FIELD_NAME__$FIELD_LOOKUP_TYPE=$VALUE` will apply the functionality that resembles [Django queryset filtering](https://docs.djangoproject.com/en/1.8/ref/models/querysets/#field-lookups), for example, `/jobs/?name__icontains="grayscale"`.

Not all fields can be ordered or filtered against, and not all field lookup types are supported for filterable fields. The supported ones are retrievable through `OPTIONS` request. An example result could be:

````
{
    "filter_fields": {
        "updated": [
            "lt",
            "gt"
        ],
        "name": [
            "exact",
            "icontains"
        ],
        ...
    },
    "ordering_fields": [
        "updated",
        "group",
        "name",
        ...
    ],
    ...
}
````

#### Validation Errors

If the `POST` request does not pass the validation, Rodan will return an object that contains all validation errors that are assigned into corresponding field names, such as:

````
{
    'workflow': ['This field is required.'],
    'status': ['Can only create a WorkflowRun that requests processing.']
}
````