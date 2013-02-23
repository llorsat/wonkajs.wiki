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

The Wonka.js server read all templates and javascript files and use the index.hbs to build the index.html for render on the browser. So if you try to run your wonka project for development on any server as apache or nginx, it won't works.

But if you generate the deploy, of course you can use apache, nginx or many other servers.