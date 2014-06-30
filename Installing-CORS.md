# Setting up CORS functionality

CORS functionality allows communication between Rodan and clients that are hosted on other domains.  Configuring CORS support on the Rodan server involves configuring Django and your web server.

## Configuring Django

The configuration variable for `django_cors_headers` must be uncommented in `settings_production.py`.  Only one of these requires changing - `CORS_ORIGIN_WHITELIST`.  The others should be fine with the values in the set in the `settings_production.py.example`.

### `CORS_ORIGIN_ALLOW_ALL`
Setting this to `True` will add `*` to the response header `Access-Control-Allow-Origin`.  You should probably keep this as `False` and specify allowed origins in `CORS_ORIGIN_WHITELIST`.

### `CORS_ORIGIN_WHITELIST`
This is a whitelist of origin IPs and/or domains that Django will allow access to.  It is recommended to add entries here instead of setting `CORS_ORIGIN_ALLOW_ALL` to `True`.

### `CORS_ALLOW_CREDENTIALS`
This tells Django whether to allow credential headers.  Keep this set to `True`.

### `CORS_EXPOSE_HEADERS`
This tells Django what headers to expose in responses.  The headers `Set-Cookie` and `Vary` are all that is required.

## Configuring your web server