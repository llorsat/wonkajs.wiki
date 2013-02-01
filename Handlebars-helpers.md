Here are some many handlebars helpers:

### Number format

Implements:
```html
{{ number_format 9999 2 }}
```

Output:

```
9,999.00
```

### equals

```html
{{ equals 0 0 }}
  <strong>Hola</strong>
{{ else }}
  <strong>Adios</strong>
{{/ equals }}
```

Output:

```
<strong>Hola</strong>
```

### greater than

```html
{{ gt 1 0 }}
<strong>Mayor que</strong>
{{ else }}
<strong>No mayor que</strong>
{{/ gt }}
```

Output:

```
<strong>Mayor que</strong>

### combobox

```html
<select>
  {{ combo 1 3 2 }}
</select>
```

Output:

```
<select>
  <option value="1">1</option>
  <option value="2" selected>2</option>
  <option value="3">3</option>
</select>
```

### App

```
<p>{{ app pkg.name }}</p>
```

Output:

```
<p>Nombre de tu proyecto</p>
```
