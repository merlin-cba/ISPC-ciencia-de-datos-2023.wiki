Para insertar nuestra planilla, primero tenemos que tener creada la planilla y luego publicarla. Para esto ultimo tenemos que ir a la siguiente opción:

![image](https://user-images.githubusercontent.com/32149800/235812205-fb810972-3155-4042-9d53-3e251aef5784.png)

Aca podemos elegir que hoja queremos disponibilizar, en nuestro caso usamos la hoja 1:

![image](https://user-images.githubusercontent.com/32149800/235812432-ffa1c8ec-ea1b-4cf3-bda2-844f5421469d.png)

Esto nos dara el link, como usamos la funcion de pandas read_html() lo dejamos en pagina web, pero si cambiamos la funcion, podemos leer CSV por ejemplo

![image](https://user-images.githubusercontent.com/32149800/235812604-eab30c5d-1609-42d5-8108-aab64e3d7a4f.png)

Este link lo usamos en la variable _url_ de nuestro script de carga. Finalmente aclaro que vamos a dejar tildada la opcion para que se actualice la planilla automáticamente, si la planilla tiene nuevas cargas, el usuario no debe hacer estos pasos nuevamente.

![image](https://user-images.githubusercontent.com/32149800/235813072-39d17d7e-8a1f-4fd2-9dac-e4b132ab09f1.png)
