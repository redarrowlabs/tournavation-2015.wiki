# Technology

## Node
This is a [Node@5.0.1](https://nodejs.org/en/) web application and NPM@3.5.2 for project and code dependencies.

## MongoDB
[MongoDB@3.2](https://www.mongodb.org/) is being used for data storage.  It is expected to be run on localhost:27017 (default port).  A data path is needed to run (default path at `c:/data/db`) but can be specified as a command line arg (`mongod.exe --dbpath path/to/store/data`).

## Webpack
[Webpack^1.12.9](https://webpack.github.io/) is used to package the client code, as well as in development for hot reload.  When developing, a webpack dev server is used to serve up the JavaScript.  This server is setup in source to host at localhost:8080 (`src/server/webpack.js` & `src/webpack/webpack.config.dev.js`).

## Babel
[Bable@^6.2.1](https://babeljs.io/) is used to allow the code to leverage ES2015.  Along with Webpack, Babel will transpile the code for ES5-friendly JavaScript.

## Express
[Express@^4.13.3](http://expressjs.com/en/index.html) is used as the web server and API.

## React-Router
[React-Router@^1.0.0](https://github.com/rackt/react-router) is used to route web server requests, as well as client side composition.

## React
[React@^0.14.3](https://facebook.github.io/react/) is used as the client and server UI framework.

# Source Structure
```
.
├── bin
|   └── run-clean.js           // Command line script to clean project
|   └── run-server.js          // Command line script to start the web server
├── src
|   └── client                 // Browser entry point to client application
|       └── app.js             // Mount and start client side application
|   └── server                 // Express server config and startup, and API logic with data access
|       └── api                // Web API logic
|           └── models         // Domain models
|           └── routes         // Web API routes and business logic
|           └── api.js         // Data access setup and web API setup
|               └── index.js   // All defined web API routes
|           └── router.js      // Web API route registration
|       └── server.js          // Express server setup, and web server routing/rendering
|       └── webpack.js         // Webpack dev server setup
|   └── shared                 // Flux + React implementation of application
|       └── actions            // Alt implementation of flux actions
|       └── components         // React UI components
|       └── stores             // Alt implementation of flux stores
|       └── instance-alt.js    // Application instance of Alt
|       └── routes.js          // React-router application setup
|   └── config.js              // Environment specific congifuration
├── static                     // Static content (images, CSS, etc)
├── views                      // Jade view template for rendered pages
├── webpack                    // Webpack configurations
|   └── webpack.config.dev.js  // Dev webpack configuration file
├── .babelrc                   // Babel configuration file
├── package.json               // Node project file.  Contains dependencies and scripts
├── server.bable.js            // babel registration (runtime transpilation for node)
```