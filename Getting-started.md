# Empezando

## Crear un proyecto

Para crear un nuevo proyecto con wonka, escribe algo como lo siguiente en tu terminal:

```
$ wonkajs project demo
```

Esto creará una plantilla para tu nuevo proyecto, la cual podrás utilizar para varíos tipos de aplicaciones.

```
404.html
crossdomain.xml
icons
libraries
package.json
stylesheets
500.html
fonts
images
main
robots.txt
core
humans.txt
index.hbs
manifest.webapp
root
```

Este nuevo proyecto por default está versionado con git, por lo que solo bastaría con añadir tu repositorio remoto y subir tu proyecto a cualquier repositorio que soporte git.

## Correr el servidor

Para correr el servidor de wonka y verificar que está funcionando, solo tienes que escribir en tu consola lo siguiente, recuerda antes colocarte dentro de la carpeta del nuevo proyecto:

```
$ wonkajs server
```

Con este comando se lanzará el servidor por default en el puerto 9300, si deseas cambiarlo, con esto basta:

```
$ wonkajs server 9700
```

Visita tu proyecto en la url:

```
http://localhost:9300
```

o en su caso:

```
http://localhost:9700
```

## Primer aplicación

Para crear una aplicación nueva, es necesario colocarte dentro de la carpeta del proyecto y escribir en tu consola:

```
$ wonkajs app books
```

Cuando este comando es ejecutado, se crea un directorio, que contiene la [estructura de una aplicación](https://github.com/llorsat/wonkajs/wiki/Application), el router genera una ruta automaticamente que linkea una url en el proyecto con esta nueva aplicación.

La nomenclatura es como sigue:

```
/#books -> books.views.Main
```

Cuando requieres crear una subaplicación, con esto basta:

```
$ wonkajs app books science
```

Y la ruta quedaría como se muestra:

```
/#books/science -> books.science.views.Main
```

Finalmente puedes visitar tu aplicación:

```
http://localhost:9300/#books
```

O en su respectivo caso:

```
http://localhost:9300/#books/science
```

##Importante

El servidor de Wonka.js lee todas las plantillas y archivos javascript, para incluirlos en el archivo index.hbs ubicado en la raíz del proyecto y posteriormente renderearlo como un index.html en el navegador. Así que si intentas correr wonka.js con algún servidor como nginx, apache o cualquier otro no funcionará.

Por otro lado, si generas el proyecto para deploy, con esto ya podrías usar cualquier servidor web que prefieras para devolver tu proyecto de wonka.js.