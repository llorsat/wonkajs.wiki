For production we recommend compress the project and upload to a server ready to display static content.

```sh
$ wonkajs deploy
```
      
With this command, wonka.js will create a folder named **deploy**, that will has the files:

```
index.html
main.css
main.js
images
icons
languages
```

Upload this folder to any server path, and points your web server to this path and your application will works.