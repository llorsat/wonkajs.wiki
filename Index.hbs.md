The index.hbs is an important file on your project, this is a handlebars template, that is used for wonka.js to build the index.html for deploy or development.

This file analize the parameters passed via handlebars to compile it.

The firs argument that analize is the development flag, that is used to build the index.html file for deploy or development.

This flag is important because when is true, the server build an index.html with all the javascript files imported and the stylesheets are loaded via less.

When this flag is false, the deploy assistant build an index.html with just one javascript and css file imported.

In both cases the handlebars templates on each application are wrote on the index.html file generated, this because we compile those templates on the fly with handlebars on client side.
