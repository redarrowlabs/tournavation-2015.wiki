# Infrastructure Configuration and Options

## Overview
The project uses Node.js by default for serving the application. In order to make this run as a service we've used NSSM (Non-Sucking Service Manager) to create an NPM service called HealthHero to allow the web app to keep running while not logged in. To build and deploy the application we utilize Jenkins master and slave servers. In a test environment we utilized two Azure VMs running on cloudapp.net. We did the builds on the Jenkins master and deployed to the Jenkins slave. Not an ideal production environment but good for testing.


## Server Options
* **Build Controller (Master)** - Server responsible for initiating the builds and hosting the CI application
* **Build Agent (Slave)** - Server responsible for executing the builds
* **QA Server** - Server for hosting a QA version of production site
* **Production Server** - Server for hosting the production site.

# Continuous Integration

## Software
[Jenkins@1.645](http://jenkins-ci.org/) for continuous integration and continuous delivery.
 
## Plugins
Jenkins is a platform that has many available plugins to make it work how you'd like. Our focus for the project has been on the easy of understanding where we are in the build or deploy at any given time and communication on successful or failed builds.

### UI
* Build Monitor View: used to get a full screen monitor view of the build projects of your choice.
* Build Pipeline Plugin: used to see the step by step flow of the build and deployment.
* Downstream Build View: used to view the full status of all downstream builds.
* Green Balls: used to display success as green instead of the blue default.

### Function
* GitHub plugin: integrates GitHub into Jenkins.
* GitHub API Plugin: GitHub API for other plugins.
* GitHub Pull Request Builder: Required for running builds when a pull request is issued.
* Git plugin: integrates Git into Jenkins.
* Hudson Post build task: Execute a post build task
* NodeJS Plugin: Not required in a Windows environment but in a Unix environment you can use this to automatically install Node to a target server.
* PowerShell plugin - used for issuing PS commands as build scripts
* Windows Slaves Plugin: required if you are running Jenkins slaves in a Windows environment.

### Communication
* Slack Notification Plugin: Used for sending notifications to Slack on each build project based on what you define.

### Build Pipeline example:
Pull Master from GitHub and Build > Stop Development Node Service > Clear Development Workspace > Deploy to Development Server > Run NPM scripts > Start Development Node Service

In this example pipeline we get the master from GitHub and run the build on the build server. If successful then we stop the HealthHero Node service that we created using NSSM and delete the current version of the site. From there we get the master from GitHub and run our NPM scripts to call to babel which is used to transpile the ES2015 JS code to ES5 so node can run it. From there we start the Node service using NSSM which makes the site accessible again.

