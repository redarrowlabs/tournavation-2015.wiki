# Process, Issue Labels, and Milestones
## Process Overview
The project is following a “Scrumban” style work queue.  To help manage the work and to keep things organized, GitHub issue labels and milestones are applied to work items.  Issues can contain more than one label and also change labels.  HuBoard helps to visually represent the status of work items as team members contribute to the project.  Once an item is in the Backlog, it is prioritized, and then moved into the Ready status for development to start. 

## HuBoard Labels - Scrumban
* Backlog
* Ready
* Working
* Code Review
* Design / UX
* Deployed (Ready for QA)
* Done

## GitHub Issue Labels
* **Bug** – an issue with the application that needs to be investigated
* **Duplicate** – a duplicate item; these should be closed when applicable
* **Enhancement** – an enhancement on an existing feature  
* **Feature Request** – a request for a new feature
* **Help Wanted** – a work item that a project contributor would like help with
* **Invalid** – something that is not valid for the project; these should be closed when applicable
* **Needs Discussion** – something that requires discussion from the project team
* **Needs More Info** – bugs or features that may need more info
* **Needs design/us** - a feature that needs some design/styling/ux work
* **Question** – a work item with an open question
* **User Story** – a new feature; preferably targeting a user behavior
* **Wontfix** – an issue or bug that will not be addressed; these should be closed when applicable

## Milestones
Milestones associate issues with specific project phases.  Milestone labels also help make items appear properly on the HuBoard.  Once prioritized into the backlog, a work item should have a milestone assigned so project contributors know when to work on it.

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