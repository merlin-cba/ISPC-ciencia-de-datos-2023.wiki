Según la estructura creada, para cargar un nuevo menú hay que seguir los siguientes pasos:

1. Ir a la carpeta: `..\templates\pages`
2. Crear el archivo HTML ej: `XXXXX.html`
4. Dentro del archivo debe tener las siguientes lineas:

    * Para traer la plantilla general: `{% extends './template/layout.html' %}`
    * Para poner el título: `{% block title %} '**TITULO**' {% endblock %}`
    * Para añadir contenido: `{% block content %} '**TODO EL CONTENIDO**' {% endblock %}`

5. Lo agregamos al bloque de menú: `..\templates\menu\menu.html`

* La estructura seria: 

``` php
# Hay que reemplazar la palabra FUNCION con la función que vamos a crear
<li class="nav-item">
    <a class="nav-link" href="{{ url_for(' funcion_menu') }}"> Menu </a>
</li>
```
6. Vamos a añadir la ruta en: `app.py`

* La estructura seria: 
``` python
# Esta va a ser la ruta que queremos registrar, cambiamos "Menu" por el que necesitemos
@app.route('/Menu')

# Creamos la función que se llama desde "menu.html"
def funcion_menu():

    # Retornamos la pagina
    return render_template('pages/XXXXX.html')
```
