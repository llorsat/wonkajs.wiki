# Getting started

## Create a project

First step is create new project, to have fun, run command:

```
$ wonkajs project demo
```

This will create a project template that you can use as base for many kinds of web applications.

## Run server

To run wonkajs server and verify that's working, just must run inside the project folder:

```
$ wonkajs server
```

With this command we launch a server on port 9300 by default, but you can change it:

```
$ wonkajs server 9700
```


## First application

To create an app, is necessary be on the project folder and run the app command:

```
$ wonkajs app books
```

When an app is created, a route links the Main view with a url.

The nomenclature is similar to:

```
/#books -> books.views.Main
```

When the app is more complex than one level:

```
/#books/science -> books.science.views.Main
```

So after app creation you can type on your browser something like this:

```
http://localhost:9300/#books
```
