On Wonka you can install 3th party applications as known as CANDIES, for many purposes.

Install candies is easy:

```sh
wonkajs candy auth
```

We have a candies repository index on (http://candies.wonkajs.com)[http://candies.wonkajs.com].

If you want to upload any candy for any purpose, follow the next steps:

Write an application that works inside a wonka project, put your stylesheets, images, fonts and libraries normaly.

Then, if you want to create a candy, you need to write a package.json file, where well be set which stylesheets, fonts, stylesheets and libraries will be import, for example:

```json
{
  "name": "auth",
  "description": "Authentication module for wonka.js",
  "version": "0.0.1",
  "author": "@jceb",
  "homepage": "",
  "_id": "auth@0.0.1",
  "resources": {
    "images": [],
    "fonts": [],
    "stylesheets": [
      "auth"
    ]
  },
  "libraries": [
    "backbone"
  ],
}
```

Then run the command:

```sh
$ wonkajs package auth
```

And then on your auth folder you need to versionize this with git and upload it to github.com.

If you want to registry your package as a candy, just go to http://candies.wonkajs.com, fill the form and that's it.

Now whoever could install your candy on their project :).