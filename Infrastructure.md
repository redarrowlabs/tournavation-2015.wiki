# Infrastructure Configuration and Options

## Overview
The project uses Node.js by default for serving the application. In order to make this run as a service we've created an NPM service called HealthHero to allow the web app to keep running while not logged in. To build and deploy the application we utilize Jenkins master and slave servers. In a test environment we utilized two Azure VMs running on cloudapp.net. We did the builds on the Jenkins master and deployed to the Jenkins slave. Not an ideal production environment but good for testing.

## How to get your own working copy of HealthHero:
* Go to https://www.vagrantup.com/downloads.html to download and install Vagrant
* Go to https://www.virtualbox.org/wiki/Downloads to download and install VirtualBox.
* Setup a directory where you want to store the application and open that directory in a command prompt.
* Run this command: *vagrant init jerry-locke/HealthHero_Jenkins_Master*
* Edit the Vagrantfile and uncomment the *config.vm.network "forwarded_port", guest: 80, host:8080* line. Change the guest port from 80 to 8080 and save the file.
* Start the server using the *vagrant up* command.
* Connect to Jenkins by using going to http://localhost:8080 on your host pc.
* Run the Build HealthHero job to build and run HealthHero.

### Additional notes on Vagrant
* To learn about the different Vagrant commands you can reference: https://www.vagrantup.com/docs/getting-started/
* A key component to the current design of Vagrant is to use NAT and not bridged networking however bridged is still an option if you want it. Additionally you can use public or private networking options. You can port forward from the host (your host) to the guest (the VM) by using the same ports or different ones (e.g. forward port 80 to 8080). If you forward port 80 to 8080 then you can just go to http://localhost on your host and you should see Jenkins (as this will forward to port 8080).

### Notes about using SSL on the site.
* For security reasons we've packaged this with a self signed cert. You will need to install your own CA cert if you want to secure the HealthHero site.

***

# Manual Configuration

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

