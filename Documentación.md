> Wonka.js es un framework javascript client-side hecho para mejorar la experiencia de programar webapps, priorizando la diversión, productividad, trabajo en equipo y código limpio. Wonka.js trabaja con convención sobre configuración y tiene dentro bibliotecas javascript populares como Backbone, jQuery, Handlebars y Bootstrap.

> Wonka.js te permite escribir webapps de forma modularizada durante el desarrollo y para producción comprimir todo tu proyecto.

### Instalar

Wonka.js no es un framework node.js, pero ha sido construido con ayuda de node.js para que sea usado en línea de comandos, por lo que para instalarlo requieres node.js y npm:

[Sigue estas instrucciones para instalar node.js y npm en tu sistema operativo.](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

Ahora que ya tienes node.js, falta instalar wonka.js, en tu consola escribe lo siguiente:

```sh
$ sudo npm install -g wonkajs
```

Al finalizar la instalación, verifica que wonka haya sido instalado correctamente, escribiendo:

```sh
$ wonkajs --version
```

Debe devolverte la versión 1.2.1 que es la más actual.

### Crear un proyecto

Como primer paso vamos a crear un proyecto que pueda ayudarte a entender como funciona wonka, escribe en tu consola:

```sh
$ wonkajs project demo
```

Con esto se creará una carpeta llamada demo en tu directorio actual, con la siguiente estructura de archivos:

```
demo:
  core/
  icons/
  main/
  stylesheets/
  fonts/
  images/
  libraries/
  root/
  manifest.webapp
  package.json
  index.hbs
```

### Correr el servidor

Para correr el proyecto, solo basta con ejecutar el comando:

```sh
$ wonkajs server
```

Una vez hecho esto, puedes ver tu proyecto en la url:

http://localhost:9300

Si por alguna razón tu puerto 9300 está ocupado, puedes correr el comando:

```sh
$ wonkajs server 9700
```

En ese caso, puedes ver tu proyecto en la url:

http://localhost:9700

### Crear una aplicación

Una aplicación es una sección dentro de tu proyecto, por ejemplo si haces una aplicación de biblioteca, podría haber las siguientes aplicaciones:

* usuarios
* libros

Para el caso de nuestro demo, vamos a crear una aplicación llamada "mod", esto lo puedes hacer con el comando:

```sh
$ wonkajs app mod
```

Una vez ejecutado el comando, a la estructura de tu proyecto se añadirá otra carpeta llamada "mod", con la siguiente arquitectura:

```
mod:
  templates/
    main.hbs
  models.js
  collections.js
  views.js
  router.js
  init.js
```

Te explicaremos un poco como funciona esta aplicación. Cuando ingresas a la url:

http://localhost:9300/#mod

Esta url llama a una ruta llamada "mod" definida dentro del archivo **router.js**, esta ruta "mod" ejecuta un método llamado main, que a su vez carga la vista "Main", que se encuentra definida en el archivo **views.js** y esta vista a su vez pinta en el navegador el contenido de la plantilla **main.hbs**

4. Applicaciones
5. Namespaces
6. Plantillas
7. Vistas
8. Modelos
9. Colecciones
10. Ruteadores
11. Internationalización
12. Fuentes, imagenes and hojas de estilo
13. Add javascript 3th party libraries
14. Production
15. Internals