Para producción te recomendamos compilar el proyecto y subir a un servidor que este preparado para desplegar contenido estático.

```sh
$ wonkajs deploy
```
      
Con este comando, wonka creará una carpeta llamada **deploy**, que contendrá los archivos:

```
index.html
main.css
main.js
images
icons
languages
fonts
```

Sube esta carpeta a alguna ruta en tu servidor, y apunta tu servidor web a esta ruta y tu aplicación debería funcionar.