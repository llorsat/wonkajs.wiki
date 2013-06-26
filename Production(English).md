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
fonts
```

Upload this folder to any server path, and points your web server to this path and your application will works.

## deploy with dotcloud.com

If you want a quick solution for upload your wonkajs project, all you have to do is install dotcloud, visit the website to install and get your key: http://dotcloud.com

Before to configure your dotcloud, to upload your project all you have to is just on your deploy folder, write a file **dotcloud.yml** with this content:

```
www:
  type: static
```

On your deploy folder, run the command to create the project on dotcloud:

```
dotcloud create example
```

and then:

```
$ dotcloud push .
```

That's it, you would visit your project on the url that dotcloud returns.
