# WebStorm IDE
We are developing this application using WebStorm IDE. It is a lightweight yet powerful JavaScript IDE, perfectly equipped for client-side development and server-side development with Node.js.
# Node.Js
[Node.js](https://nodejs.org/en/) is an open-source, cross-platform JavaScript runtime environment for developing a diverse variety of server tools and applications. Although Node.js is not a JavaScript framework, many of its basic modules are written in JavaScript, and developers can write new modules in JavaScript. The runtime environment interprets JavaScript using Google's V8 JavaScript engine.
Download the Windows installer from the Nodes.js [Click Here](https://nodejs.org/en/download/) for download instructions.

## Test Node on your command prompt
`node -v`
This should print a version number, so you’ll see something like this `v6.10.1`

# npm
[npm](https://www.npmjs.com/) is the package manager for JavaScript and the world’s largest software registry. Discover packages of reusable code — and assemble them in powerful new ways.  
`npm install -g`  
Install the dependencies in the local node_modules folder.  
`-g` it installs the current package context (ie, the current working directory) as a global package.  
## Test npm on your command prompt
`npm -v`
This should print a version number, so you’ll see something like this `4.4.4`  
To update npm run this command `npm update -g`  
# Angular - CLI
The Angular CLI is a tool to initialize, develop, scaffold and maintain Angular applications  
#### install  
`npm install -g @angular/cli`  
Generating and serving an Angular project via a development server Create and run a new project:  
`ng new my-project`  
`cd new-project`  
`ng serve`  
Navigate to <http://localhost:4200/> The app will automatically reload if you change any of the source files.  
### Running unit tests
`ng test`
Tests will execute after a build is executed via Karma, and it will automatically watch your files for changes.  
### Running end-to-end tests  
`ng e2e`  
Before running the tests make sure you are serving the app via ng serve. End-to-end tests are run via Protractor.  