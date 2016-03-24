The interactive RunJob API provides an interface for user to work with Rodan. There are two APIs for this functionality:

````
/interactive/RunJob_UUID/acquire/
/interactive/RunJob_UUID/Token/(sub URL)
````

The idea behind is that the user has to acquire a "lock" before they start working on an interactive RunJob. This is done through the first API (`acquire`). The acquisition, if successful, only ensures a certain seconds of the user's lock, and thus the Rodan client has to extend the lock before the previous one expires. The `acquire` API, if successful, returns a token and expiry time.

Using the token, the user then accesses the second API to retrieve the interactive interface. Rodan supports sub-URLs for sub interfaces and Ajax purposes. At last, the user sends a POST to store the result of the interactive RunJob.

A recommended client UX design is to load the interactive interface as an `<iframe>` while keeping `POSTing` the `acquire` API in the background.

[[images/client_interactive_runjob_interface.png]]