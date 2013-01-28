## App files

You can start an app with the command:

```
$ wonkajs app books
```

This will create the next files on project directory:

```
- books/
  collections.js
  init.js
  models.js
  -templates/
    main.html
  views.js
```

When you create an application, each files does:

* init: Define the namespace for the application. This allows to modularize the project.
* router: Routes urls to views on any application.
* models: Here is where you can define your models, those can be connected to any api or not.
* collections: Here you can define your collections, this is like an array of models, those can be connected to any api or not, just like models.
* views: Here there are the views, this views connect the models or collections with the templates.
* templates: Here are your html templates, that will be used for views, to fill with models or collections data.

## Demo app

Let's inspect the way to implements an application, let's do an app consuming the twitter api.

First we need the url to call for twitter statuses, this is:

