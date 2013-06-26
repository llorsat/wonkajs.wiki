##How wonka.js works?

Wonka.js has two behaviours, one for development and another for deploy.

So, you'll find hacks for development and others for deploy.

###Create project

When you run the project command, we copy a project template, this script is on **scripts/project.js**.

###Run server

When you run the development server, we open a socket for http on port 9300 or which you give.

When you open the url on the browser, we review the filename, and if it is the index, we read the index.hbs on the project and compile with handlebars, this index.hbs has defined where to write scripts and stylesheets for development or production and return this new content to the browser.

Later each request we just read the file and return to the browser. Just we do this special thing with index.

This script is on **scripts/server.js**

###i18n

When you run the i18n script we search on all files **.html** and **.js** on the project, except the files that are into the folders defined on **settings.i18n.blacklist** section of **package.json** file and write them on the current file into languages folder. The file name is setted on the **settings.i18n.languages** section of **package.json** file.

This script is on **scripts/i18n.js**

###app

The app command read the app template on **templates/app**, set the app name where is necessary on the files and write into app folder created into the project folder. Also add the application path to the **package.json** on the section **settings.environment.applications**.

This script is on **scripts/application.js**

###deploy

Finally when you have finished your code, you can do deploy. This command compress the javascript and stylesheets files, copy the folders defined on **settings.deploy.folders** and put all this into the deploy folder created into project directory.

Also get the index.hbs and compile with handlebars, passing a development flag as false and all templates on applications folders to generate the index.html for deploy.

This script is on **scripts/deploy.js**