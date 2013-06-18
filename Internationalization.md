##Establecer un idioma

Wonka.js tiene un motor de internacionalización, implementarlo es muy fácil, todo lo que tienes que hacer es agregar un isocode de idioma en el archivo package.json:

```
...
  "i18n": {
    "languages": [
      "en",
      "es"
    ],
...
```

##Localizar cadenas

Despues de esto, tu puedes editar cualquier plantilla, por ejemplo **root/templates/main.hbs**, edita lo siguiente:

```
<h1>I'm running!</h1>
```

a esto:

```
<h1>{{ __ "I'm running!" }}</h1>
```

Tambien si necesitas localizar alguna cadena en tu código javascript, puedes hacerlo:

```
__('String to locale')
```

Finalmente genera el archivo de idioma, escribiendo en consola lo siguiente:

```
$ wonkajs i18n
```

Este comando encontrará en los archivos html y javascript las cadenas para localizar y creará los archivos json correspondientes a cada idioma en la carpeta **languages**, por ejemplo en el archivo es.json:

```
{
  "I'm running!": "Estoy corriendo!"
}
```
Ahora puedes visitar tu proyecto:

```
http://localhost:9300
```

## Prueba

Si tienes instalado firebug o desde la consola de chrome, escribe lo siguiente:

```
setLanguage('es')
```

Ahora recarga tu navegador y veras que en vez de "I'm running" ahora dice "Estoy corriendo".

## Como implementarlo en el mundo real

Si quieres implementarlo, puedes poner un combobox o unos links para cambiar el idioma, necesitaras al final implementar en algun lado la función **setLanguage** e inmediatamente recarga la página **location.reload(true)** o haz render de la vista actual.
