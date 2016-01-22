# Infrastructure Configuration and Options
## Infrastructure Overview
The project uses Node.js by default for serving the application. In order to make this run as a service we've used NSSM (Non-Sucking Service Manager) to create an NPM service called HealthHero to allow the web app to keep running while not logged in. To build and deploy the application we utilize Jenkins master and slave servers. In a test environment we utilized two Azure VMs running on cloudapp.net. We did the builds on the Jenkins master and deployed to the Jenkins slave. Not an ideal production environment but good for testing.


## Infrastructure Server Options
* **Build Controller (Master)** - Server responsible for initiating the builds and hosting the CI application
* **Build Agent (Slave)** - Server responsible for executing the builds
* **QA Server** - Server for hosting a QA version of production site
* **Production Server** - Server for hosting the production site.

# Continuous Integration

## Software
[Jenkins@1.645](http://jenkins-ci.org/) for continuous integration and continuous delivery.
 
## Plugins

