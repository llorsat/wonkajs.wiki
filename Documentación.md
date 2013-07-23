> Wonka.js is a javascript client-side framework, built to enhance the experience to develop webapps, prioring fun, productivity, team work and clean code. Wonka.js works with convention over configuration and has inside many popular libraries like Backbone, jQuery, Handlebars and Bootstrap.

> Wonka.js allow you write webapps modularized while developing and compress for production.

### Install

Wonka.js is not a node.js framework, but has been built white node.js help to be used into command line, so you need to install node and npm.

[Follow these instructions to install node an npm on your OS.](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager)

Now that node and npm has been installed, just need to install wonka.js, write on your shell:

```sh
$ sudo npm install -g wonkajs
```

Verify that wonka has been installed successfully, run:

```sh
$ wonkajs --version
```

This command will return 1.2.0 that's our last release.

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