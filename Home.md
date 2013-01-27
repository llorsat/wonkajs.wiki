# WELCOME TO WONKAJS WIKI

1. [Install and configure](https://github.com/llorsat/wonkajs/wiki/Install-and-configure)
2. [First application](https://github.com/llorsat/wonkajs/wiki/First-application)
3. Applications
4. Templates
5. Views
6. Models
7. Collections

## Internacionalization (i18n)

To generate language files:

```
$ wonkajs i18n
```

This command will find string on html and javascript file to localize.

To get this works, you must declare your string on javascript files with function **__**, for example:

```
var message = __('String to locale');
```

Or if you want to locale any string on any template, just use the handlebars helper:

```
<p>{{ __ "String to locale" }}</p>
```

## Deploy

To deploy your project, we recommend compress the project and upload to a server ready to display static content.

To deploy your project, just need to run:

```
$ wonkajs deploy
```

With this commando, will be created a **deploy** folder, that will has the files:

* index.html
* main.css
* main.js
* images
* icons
* languages

Upload this folder to your server, target to your web server and ready, your application will works.