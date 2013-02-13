# Getting started

## Create a project

First step is the new project creation:

```
$ wonkajs project demo
```

This will create a project template that you can use as base for many kinds of web applications.

## Run server

To run wonkajs server and verify that is working, just must run inside the project folder:

```
$ wonkajs server
```

With this command we launch a server on port 9300 by default, but you can change it:

```
$ wonkajs server 9700
```

Visit your project on:

```
http://localhost:9300
```

or in their case:

```
http://localhost:9700
```

## First application

To create an app, is necessary be on the project folder and run the app command:

```
$ wonkajs app books
```

When this command is runned, a router links the Main view on application with an url.

The nomenclature is similar to:

```
/#books -> books.views.Main
```

When the app is more complex than one level you could create it, typing on your shell:

```
$ wonkajs app books science
```

And the router would be:

```
/#books/science -> books.science.views.Main
```

Finally you can visit your new application on:

```
http://localhost:9300/#books
```

Or in their case:

```
http://localhost:9300/#books/science
```

##Important

Consider when you work with applications, that the files for development loads on the next order:

First all the templates on each application declared on **package.json** file on section **settings.environment.applications**.

Later all the libraries defined on the **package.json** file on the section **settings.environment.libraries**.

Later the applications, on the order declared on **package.json** file on the section **settings.environment.applications**.

And the files on each application loads on the next order:

1. init.js
2. models.js
3. collections.js
4. views.js
5. init.js

Finally loads the main files defined on **package.json** file on the section **settings.environment.main_files**.