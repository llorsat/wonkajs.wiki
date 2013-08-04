On Wonka you can install 3th party modules as known as CANDIES, for many purposes.

Install candies is easy:

```sh
$ wonkajs candy auth
```

**Consider** that if the candy that you have installed, include stylesheets, you have to import them into **stylesheets/ui.less**.

We have a candies repository index on http://candies.wonkajs.com, where you can find many candies for any porpuse.

We have two categories for the candies **app** and **library**.

### Candy app

To build a candy app, you have to create an application with **wonkajs app appname**, put the libraries, stylesheets, fonts and images on their respective folder.

Then, to create your candy, you need to write a package.json file inside the app, where will be set which stylesheets, fonts, stylesheets and libraries will be import, for example:

```json
{
  "name": "auth",
  "description": "Authentication module for wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "auth@0.0.1",
  "resources": {
    "images": [
      "auth"
    ],
    "stylesheets": [
      "auth"
    ]
  },
  "libraries": [
    "backbone"
  ],
}
```

Then run on your project directory, the command:

```sh
$ wonkajs package auth
```

And then on your auth folder you need to versionize this with git and upload it to http://github.com.

If you want to registry your package as a candy, just go to http://candies.wonkajs.com, fill the form and that's it.

Now whoever could install your candy on their project :).

### Candy lib

To build a Candy lib, is just a little different, you need to create a folder inside your project(For example: bootstrap), then put your libraries, stylesheets, images, fonts, on their respective folders at your project, write the package.json file:

```json
{
  "name": "bootstrap",
  "description": "Bootstrap for wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "bootstrap@0.0.1",
  "resources": {
    "images": [
      "bootstrap"
    ],
    "stylesheets": [
      "bootstrap"
    ]
  },
  "libraries": [
    "bootstrap"
  ],
}
```

Finally, write the command:

```sh
$ wonkajs package bootstrap
```

With this all the libraries, stylesheets, fonts and images will be imported inside the bootstrap folder, now versionize with git and upload it to http://github.com. And follow the same process of registration on http://candies.wonkajs.com.
