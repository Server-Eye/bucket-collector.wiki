# Development

## Required tools

The following tools are required to install and run the bucket-collector:

### Git

Download and install [git](https://git-scm.com/). Git is a version control system and used by NPM to download the current version of the required packages.

### NodeJS

Download and install [NodeJS](https://nodejs.org/en/). NodeJS is a JavaScript runtime environment and needed to execute the bucket-collector from source, as well as to bundle the bucket-collector into a standalone [electron](http://electron.atom.io/)-app.

NodeJS is bundled with the node-package-manager (short NPM) which is used to download and install packages required by the bucket-collector. To download the required packages use `npm install` in the root-dir of the bucket-collector.

### Gulp

Install gulp via `npm install -g gulp`. Gulp is a NodeJS-package which is used to speedup repeatedly occuring tasks like resetting the installation, cleaning the repository or building the documentation. Gulp is used via the CLI. Run `gulp` in the root-dir of the bucket-collector to view all available tasks.

#### Gulp-tasks

A gulp-task is started by calling `gulp [taskname]` in the root-directory of the bucket-collector. 

Some of the available gulp-tasks are:

1. `clean`
    - Removes build-files, documentation, installed packages and all settings. Leaves an unconfigured, uninstalled version of the bucket-collector
2. `docs`
    - Builds the documentation of the source-code (in the `docs`-directory)
3. `install`
    - Installs the required node-modules for the bucket-collector
4. `build`
    - Builds a standalone electron-app from the sources in `/src`. Your current settings will not be included in the completed build.

## Running from source

There are two ways to run the bucket-collector from source:
- as a node-application for testing and running on a server or
- as an electron-app.

Before doing either of those, make sure to install the required dependencies by using the `install-dev`-gulp-task.

### Running as a node-app

Change into the `src`-directory and use the command `node node.js` to run the start-file of the node-application. This will start the bucket-collector as a NodeJS-application. Use your browser to access the UI via `http://127.0.0.1:8080/`. Logmessages of the bucket-collector will be displayed in the console. Use the bucket-collector as a node-app if you want to develop new reactions.

### Running as an electron-app

Change into the `src`-directory and use the command `./node_modules/.bin/electron .` to run the start-file of the electron-app. This will start the bucket-collector as an electron-app. An UI-window will open. As with the node-app, the UI can also be accessed in your browser via `http://127.0.0.1:8080/`, however, no messages will be logged into the console. Use this to test your finished reaction.

## Developing a new reaction

The currently available APIs to develop new reactions can be found here:
* [Reaction-API](https://github.com/Server-Eye/bucket-collector/wiki/Reaction-API)
* [Config-API](https://github.com/Server-Eye/bucket-collector/wiki/Config-API)
* [DataStore-API](https://github.com/Server-Eye/bucket-collector/wiki/DataStore-API)
* [Settings-Scheme-API](https://github.com/Server-Eye/bucket-collector/wiki/Settings-Scheme-API)

In addition you can read the documentation of the development of the mail-reaction [here](https://github.com/Server-Eye/bucket-collector/wiki/Development-Diary---Mail-Reaction-Part-1).