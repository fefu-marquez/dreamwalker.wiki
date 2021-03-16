# World Building Wiki

Esta sección de la wiki está pensada para poner información referida al mundo y los personajes del juego. 

## Páginas

Cada página sigue alguno de los siguientes formatos (links a las plantillas):

- [[Lugar|Plantilla: Lugar]]. Cualquier porción de espacio físico. Puede ser desde un país, hasta un bosque. La plantilla en sí está pensada para una ciudad.
- [[Organización|Plantilla: Organización]]. Cualquier organización relevante para el juego.
- [[Personaje|Plantilla: Personaje]]. Los personajes que aparecen en la historia, incluído el personaje principal.
- [[Criaturas|Plantilla: Criaturas]]. Diferentes monstruos, especies o razas que habitan el mundo. La plantilla está pensada para razas mágicas del estilo de D&D.

Cualquier página que no encaje en una de las categorías anteriores puede (o no) usar la siguiente [[Entrada Genérica|Plantilla: Entrada Genérica]].

No es necesario completar la plantilla entera en el momento en que se crea. Cada plantilla tiene una sección con el estado en que se encuentra. 

Algunos lineamientos para determinar el estado:

- Borrador: la página fue creada. A lo mejor contiene una descripción general.
- 

### Vincular a otras páginas

Para vincular a otra página de la wiki, se utiliza el siguiente texto:

```[[Nombre a mostrar|Nombre página#título-cambiando-espacios-por-guiones]]```

La versión simplificada es simplemente usar `[[Nombre página]]` y se vinculará automáticamente mostrando el nombre de la página.

En términos de qué vincular y cuándo, como regla de pulgar, cada vez que se realice una mención explícita a la página, vincularla. Con esto, me refiero a que si, por ejemplo, yo estoy escribiendo la página de un personaje que se llama Alberto, y que tiene una hermana llamada Belén, tengo que vincular a Belén cada vez que escriba su nombre. No es el caso, si la menciono como "la hermana de Alberto". 

La excepción a esta regla es cuando nunca se hizo una mención explícita a la página. Entonces, se debe vincular la primera vez que se la menciona.

#### Vincular páginas no creadas

Se pueden vincular páginas que no existen. GitHub genera un link que nos llevará a la pantalla para crearlas.

#### Vincular a un título interno de una página

A veces, es posible que nos interese crear un vínculo que nos lleve directamente a una sección de una página de la wiki. Es posible crear anchors a los títulos de la wiki usando el formato mostrado anteriormente para generar el vínculo. Simplemente ponemos el nombre de la página (si es dentro de la misma página se omite), seguido de un `#` y el título cambiando los espacios por `-`.