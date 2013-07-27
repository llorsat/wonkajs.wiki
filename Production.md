To send your project to production, we give you an useful command:

```sh
$ wonkajs deploy
```

This create a folder called **deploy** with your code compressed and copy your fonts, images, languages and icons folders into.


```
deploy:
  fonts/
  images/
  icons/
  languages/
  index.html
  main.css
  main.js
  package.json
  manifest.webapp
```

You can upload this folder to any static content server and there you go, your new application will work. Congratulations!