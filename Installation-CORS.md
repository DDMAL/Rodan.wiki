# Setting up CORS functionality

CORS functionality allows communication between Rodan and clients that are hosted on other domains.  Configuring CORS support on the Rodan server involves configuring Django and your web server.

## Configuring Django

The configuration variable for `django_cors_headers` must be uncommented in `settings_production.py`.  Only one of these requires changing - `CORS_ORIGIN_WHITELIST`.  The others should be fine with the values in the set in the `settings_production.py.example`.

### `CORS_ORIGIN_ALLOW_ALL` (True|False)
(True|False)



## Configuring your web server