En un proyecto, existen las carpetas **images**, **fonts** and **stylesheets**.

# Archivos LESS

El archivo **ui.less** es el archivo principal, que es invocado en modo desarrollo y a su vez este archivo importa todos los ficheros de estilos que se encuentren en la carpeta stylesheets, si deseas agregar un nuevo archivo less, tienes que crear dentro de la carpeta stylesheets una nueva carpeta y dentro escribir el archivo .less con el mismo nombre de dicha carpeta, para importarlo en tu ui.less, bastaría con hacer:

```css
@import "example/example.less";
```

#Imagenes

Si quieres importar imagenes en los archivos less solo tiene que usar la variable images-route:

```css
background: url("@{images-route}/logo.png");
```

Si quieres importar imagenes en archivos html, solo tienes que escribir **/images/**:

```html
<img src="/images/logo.png" alt="Logo">
```

#Fuentes

Si quieres importar las fuentes en archivos less solo tienes que usar la variable fonts-route:

```css
@font-face { font-family:Helvetica; src:url('@{fonts-route}/HelveticaMedium.otf'); }
```

Si quieres importar fuentes en tus archivos html, solo usa la ruta **/fonts/**:

```html
<style>
@font-face { font-family:Helvetica; src:url('/fonts/HelveticaMedium.otf'); }
</style>
```

**IMPORTANTE**

Nunca edites el archivo settings.less.