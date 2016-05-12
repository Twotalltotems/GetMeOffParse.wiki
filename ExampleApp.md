The example app in this repo is a basic example of a Parse Server app.  

### Install Node.js
To install Node.js, go to the node website [Node.js](https://nodejs.org/en/) and follow the instructions to install.

### Install Mongodb Runner
To Install mongodb-runner, make sure you have node.js installed, then run the following in terminal 
```bash
npm install -g mongodb-runner
```  
start mongodb-runner by running the following
```bash
mongodb-runner start
```  
You will now have a local MongoDB instance at mongodb://localhost:27017/dev

### Example Project
To run the example project, clone this repo onto your computer and navigate the ExampleApp directory.
Run
```bash
npm install
```
to install any dependencies. Then run
```bash
npm start
```
to start the app. Once you see ```parse-server-test running on port 1337``` printed on your terminal window, Parse Server will be running at http://localhost:1337/parse  

To make sure this is running correctly go http://localhost:1337/test and follow the test instructions.  

### Cloud Code
To start writing custom cloud code function, navigate to ExampleApp/app/cloud/main.js and start writing some cloud code functions. Refer to the [Parse Cloud Code docs](https://parse.com/docs/cloudcode/guide) for help writing cloud code.
