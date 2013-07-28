Para que tu proyecto se vaya a producción, te proveemos de un comando muy útil:

```sh
$ wonkajs deploy
```

Que genera una carpeta deploy con todo tu código comprimido y tus carpetas de fuentes, imágenes, idiomas, íconos.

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

Esta carpeta puedes subirla en cualquier servidor de contenido estático y ya está, tienes tu aplicación corriendo. ¡Felicidades!