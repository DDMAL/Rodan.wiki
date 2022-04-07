It is also possible to work on Rodan-Client with this setup. Normally the Rodan-Client is transpiled, minified, and served from the Nginx container, but the Nginx container does not have node.js, npm or yarn installed. The Rodan-Client is built in the Rodan-Client container and by using multi-stage builds we just copy the finished files from the optional Rodan-Client image over to the Nginx image when it's finished building. To work on Rodan-Client, we spin up the optional `rodan-client` image and launch the development server on another port. This also gives the added bonus of having the original Rodan-Client and your new changes accessible for a side-by-side comparison if you need it.

### Setup

- Prior to working on `Rodan-Client`, you must download the submodules. Please refer to **"Git Submodule Setup"** for more information.
- Rodan must also be working. Please refer to **"Working on Rodan"**.
- You can start the Rodan-Client container by running the following command

```shell
make run_client
```

- Start the development server by running the following commands

```shell
docker-compose -f rodan-client.yml exec rodan-client bash
/run/start
```

You can then visit http://localhost:9002 
All changes to any javascript file will automatically rebuild the site, but changes to the HTML or CSS will not.
