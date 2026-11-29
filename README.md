# GTA VI - Los Santos Online

## Enlace al repositorio de GitHub

Repositorio Github Pedro Moreno (https://github.com/pedromorepale-dotcom/GTA-Los-santos-main)

## Resumen de la práctica

En esta práctica hemos creado un panel de misiones de GTA VI con PHP y HTML. El usuario introduce el nombre de su personaje, elige la dificultad y el protagonista y puede añadir un comentario. Al enviar el formulario se muestran las misiones de la dificultad elegida, sus recompensas y el total de dinero que se puede conseguir.

Hemos utilizado Visual Studio Code y Docker para realizar la práctica. Para arrancar el entorno utilizamos:

```bash
docker compose up -d
```

Después entramos en `http://localhost:8080` desde el navegador.

## Funcionamiento del código

- `index.php`: contiene el formulario y envía los datos mediante POST.
- `procesar.php`: recoge los datos, los valida y redirige a la página de resultados mediante GET.
- `resultados.php`: muestra las misiones filtradas, las estrellas, el comentario y las recompensas.
- `includes/config.php`: contiene las constantes de la aplicación.
- `includes/datos.php`: contiene los arrays de misiones, personajes y dificultades.
- `includes/funciones.php`: contiene las funciones que utilizamos en la práctica.
- `includes/header.php` y `includes/footer.php`: contienen la cabecera y el pie de página que reutilizamos mediante `include`.
- `docker-compose.yml`: configura el contenedor PHP con Nginx y el puerto 8080.

## Mejoras realizadas

### Mejora 1. Generar estrellas según la dificultad

Hemos añadido la función `generarEstrellas()` en `funciones.php`. Dependiendo de la dificultad, la función devuelve una, dos o tres estrellas. Para ello utilizamos condiciones `if`, un bucle `for` y `return` para devolver el resultado.

![Función generarEstrellas](img/img-01.png)

En `resultados.php` hemos sustituido el código anterior por una llamada a la función dentro del `foreach` de las misiones.

![Llamada a la función](img/img-02.png)

En el navegador se puede comprobar que las misiones difíciles tienen tres estrellas. Esta captura también sirve para comprobar la ordenación de la mejora 5.

![Estrellas en la web](img/img-15.png)

### Mejora 2. Añadir un nuevo personaje

En el array `$personajes` de `datos.php` hemos añadido un personaje nuevo llamado Pedro Moreno. No ha sido necesario modificar el desplegable porque ya se genera automáticamente con un `foreach`.

![Nuevo personaje en el array](img/img-03.png)

Aquí se puede ver que el personaje aparece junto a los otros tres en el formulario.

![Nuevo personaje en el formulario](img/img-03-web.png)

### Mejora 3. Mostrar la misión más cara

Hemos creado la función `obtenerMisionMasCara()` en `funciones.php`. Recorre el array de misiones mediante `foreach` y compara las recompensas para quedarse con la mayor.

![Función misión más cara](img/img-04.png)

En `resultados.php` llamamos a la función pasando el array completo de misiones.

![Llamada a la función](img/img-05.png)

Después añadimos un apartado para mostrar el nombre de la misión y su recompensa utilizando `number_format()`.

![Código del apartado de recompensa](img/img-06.png)

En la web aparece Asalto al tren como la misión más cara, con una recompensa de 500.000 GTA$.

![Misión más cara en la web](img/img-07.png)

### Mejora 4. Añadir un comentario

En `index.php` hemos añadido un campo de texto opcional llamado `comentario` con un límite de 250 caracteres en el formulario.

![Campo comentario](img/img-08.png)

En `procesar.php` recogemos el comentario mediante POST. En la versión final también comprobamos su longitud en el servidor antes de enviarlo.

![Recogida de datos mediante POST](img/img-09.png)

Añadimos el comentario al array de parámetros que se envía a `resultados.php` utilizando `http_build_query()`.

![Envío del comentario](img/img-10.png)

En `resultados.php` recogemos el comentario mediante GET.

![Recogida mediante GET](img/img-11.png)

Después lo mostramos con `htmlspecialchars()` para evitar que el texto introducido se interprete como código HTML.

![Mostrar el comentario](img/img-12.png)

En esta captura se ve el nuevo campo en el formulario de la página web.

![Comentario en el formulario](img/img-13.png)

### Mejora 5. Ordenar las misiones por recompensa

Hemos utilizado `usort()` en `resultados.php` después de filtrar las misiones por dificultad. Comparamos las recompensas de dos misiones para ordenarlas de mayor a menor.

![Ordenación con usort](img/img-14.png)

En el navegador podemos ver que Asalto al tren (500.000 GTA$) aparece antes que Golpe a la joyería (350.000 GTA$). La recompensa total de las dos misiones es de 850.000 GTA$.

![Misiones ordenadas](img/img-15.png)

## Elementos no realizados

Se han incluido las cinco mejoras propuestas. No se han añadido campos independientes para la ciudad de origen ni el nivel de peligrosidad, ya que el formulario de los pasos de la práctica se centra en el nombre, la dificultad y el protagonista. Tampoco se utiliza una base de datos, porque los datos se guardan en arrays.

## Problemas encontrados y su solución

Al cambiar el código de las estrellas dejamos un comentario con `//` fuera de las etiquetas PHP, por lo que aparecía escrito en la página web. Lo hemos cambiado por un comentario HTML para que no se muestre.

También faltaba cerrar correctamente la etiqueta `h3` del apartado de la misión más cara. Se ha corregido para que el HTML se muestre correctamente. Además, hemos añadido una comprobación de longitud del comentario en PHP, aparte del límite del formulario.

Las capturas son del desarrollo de la práctica, por lo que algunas muestran el código anterior a estas últimas correcciones.

## Elementos destacables del desarrollo

Lo más destacable ha sido utilizar funciones para no repetir código y separar los archivos con `include`. También hemos trabajado con arrays asociativos, bucles `for` y `foreach`, el envío de formularios mediante POST y la recogida de datos mediante GET. Para ordenar las misiones hemos aprendido a utilizar `usort()` y para mostrar los datos del usuario usamos `htmlspecialchars()`.

## Conclusiones personales

Con esta práctica hemos aprendido a organizar mejor una aplicación en PHP y a relacionar varios archivos entre sí. Las mejoras nos han servido para entender cómo añadir nuevas funciones a un código que ya estaba hecho sin tener que empezar de nuevo. Lo que más nos ha ayudado ha sido comprobar cada cambio en el navegador para ver si funcionaba correctamente.
