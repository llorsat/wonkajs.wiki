##How wonka.js works?

Wonka.js has two behaviours, one for development and another for deploy.

So, you'll find hacks for development and others for deploy.

###Create project

When you run the project command, we copy a project template, this script is on **scripts/project.js**.

###Run server

When you run the development server, we open a socket for http on port 9300 or which you give.

When you open the url on the browser, we review the filename, and if it is the index, we read the index.html on the project and join with a complete html file described on **templates/index.template** that has a space for the scripts and stylesheets for development and return this new content to the browser.

Later each request we just read the file and return to the browser. Just we do this special thing with index.

This script is on **scripts/server.js**

An important thing to consider, for development we use the script **core/run.js** on the project folder to pull the templates, get all the scripts name to build the scripts array to pass to requirejs and finally on the callback of require we run the function main that's defined on the file **main/main.js** on the project folder.

The script **core/run.js** read all the templates and append them all to the index.html when the document is ready. Then read all the js files to call with requirejs, the order of load is first the libraries defined on package.json, later the applications with each file on the next order, first init, later models, collections, views and finally router. After the applications has been exported, follow the main files and then when all are imported, the main function runs.

###i18n

When you run the i18n script we search on all files **.html** and **.js** on the project, except the files that are into the folders defined on **settings.i18n.blacklist** section of **package.json** file and write them on the current file into languages folder. The file name is setted on the **settings.i18n.languages** section of **package.json** file.

This script is on **scripts/i18n.js**

###app

The app command read the app template on **templates/app**, set the app name where is necessary on the files and write into app folder created into the project folder. Also add the application path to the **package.json** on the section **settings.environment.applications**.

This script is on **scripts/application.js**

###deploy

Finally when you have finished your code, you can do deploy. This command compress the javascript and stylesheets files, copy the folders defined on **settings.deploy.folders** and put all this into the deploy folder created into project directory.

Also join the templates, get the index.html content on the project directory and insert this content into the index template content on **templates/index.template** but this time with the compressed scripts and stylesheets, write this on **deploy/index.html** and that's all what the deploy command does.

This script is on **scripts/deploy.js**