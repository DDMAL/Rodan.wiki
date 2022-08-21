It is also possible to work on Rodan-Client with this setup. Normally the Rodan-Client is transpiled, minified, and served from the Nginx container, but the Nginx container does not have node.js, npm or yarn installed. The Rodan-Client is built in the Rodan-Client container and by using multi-stage builds we just copy the finished files from the optional Rodan-Client image over to the Nginx image when it's finished building. To work on Rodan-Client, we spin up the optional `rodan-client` image and launch the development server on another port. This also gives the added bonus of having the original Rodan-Client and your new changes accessible for a side-by-side comparison if you need it.

### Setup
- Rodan must be working to get started with client. Please refer to **"Working on Rodan"**.

- Go to the rodan-client directory and follow the instructions in the README file.
```

You can then visit http://localhost:8080
All changes to any javascript file will automatically rebuild the site, but changes to the HTML or CSS will not.
