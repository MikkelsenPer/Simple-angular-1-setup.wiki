# GET STARTED WITH ANGULAR

## Setup the basic environment
First you need to setup the environment – you need a package manager that makes it possible to install dependencies. For this we use npm. NPM is part of the Node.js installation. So the first thing you need to do is to install node.js:

Link to node.js: [NodeJS](https://nodejs.org/en/)

During the installation you might have to choose if the product should be used from
command line and that it should be on the $Path – say yes to this part if you are asked
For this project nodejs 4.4 version has been used. 
You will see that some projects also use the package manager ‘bower’. This project will not use ‘bower’ but the concept is the same as for npm. You have the same commands in ‘bower’ as you have in npm but for this project all the packages are available through npm. 

In the following when you install packages then make sure that it is done from the command line in the root of the project.

You will need to install git. Git is used by the package manager to install/download packages.
You can use npm (installed by node.js) to install git. We will install git global (-g).

In the commandline (project root) write: 
`npm install git -g`



## IDE
You will also need an IDE for working with Angular. For this project ‘Sublime Text’ has been used. 

	Link to [Sublime Text](https://www.sublimetext.com/).


## PREPARE THE PROJECT
After you have downloaded the project (SA) to your local drive and it should look like this, after it has been unzipped:
 
Root->app

The project comes with no configuration files but only with some html and java script files inside the app folder. The purpose with this project is to get familiar with creating the configuration for an angular project. 


### NPM configuration
Let’s start by creating a file for npm configuration. This is done by opening the command line and type npm init (at the project root):
 
In the commandline (project root) write: `npm init`

This will walk you through setting the configuration file up – you can just press enter to all the questions and use the defaults.
    Except for the entrypoint type `app/app.js` instead. 
If everything goes well you should see a new file package.json in the root folder. This folder contains the basic npm configuration for the project. 

    {
      "name": "sa",
      "version": "1.0.0",
      "description": "Simple angular project",
      "main": "app/app.js",
      "dependencies": {},
      "devDependencies": {
   
      },
      "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
      },
      "author": "Per Mikkelsen",
      "license": "ISC"
     }
 
The file is used by npm and you can update it automatically when installing modules from npm (we will try that later). 


## Install the build tool
You also need a build tool for building the project and for other tasks like starting a webserver and updating the html with dependencies that you have installed.
We will be using Gulp as our build tool. Gulp can be installed with npm – here we do not use the –g parameter. If we did the package.json would not get updated and we like it to be updated.
 
In the commandline (project root) write: `npm install gulp --save-dev`

After the gulp installation you will see that the directory ‘node_modules’ now contains different new modules (it was empty before installing gulp). Also the package.json file has been updated.

## Webserver – gulp-webserver
To test/run the angular app you need to have a webserver (if you just open the index.html file in a browser with no webserver then you will see that not all will work. ngRoute will not work) 
Install webserver with livereload (changes in the code has direct affect in the browser). This is done with npm.
 
In the commandline (project root) write: `npm install gulp-webserver --save-dev`

## Configuration of gulp
Gulp is used as the builder for the project. For this to work you need to make a configuration. First you need to create an empty file in the project root (where your package.json file is located) and name it ‘gulpfile.js’.

 You now need to create the task that can be used for the gulp-server and for wiredep.
Write the following task in the empty file and save it:

    var gulp = require('gulp');
    var webserver = require('gulp-webserver');
    gulp.task('serve', function() {
      gulp.src('.')
        .pipe(webserver({
          livereload: true,
          directoryListing: true,
          open: "app/index.html"
        }));});

The file now has to task (serve and bower) that can be started from the commandline by writing gulp <task name>.

At this moment we need to install angular. This can also be done from npm:

 In the commandline (project root) write: `npm install angular --save-dev`

This project also uses ng-routevand in angular 1.5 ngRoute is separated from the core angular and needs to be installed separately. Again this can be done from npm.

 In the commandline (project root) write: `npm install angular-route --save-dev`


# VIEW THE PROJECT IN A BROWSER
Start the gulp task ‘serve’ and you should see the angular app in a browser.

 In the commandline (project root) write: `gulp serve`. This will start the browser with the angular application.

![Angular app running on localhost](https://github.com/MikkelsenPer/Simple-angular-1-setup/blob/master/angular.jpg)

 

 