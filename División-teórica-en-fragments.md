- **Menú en la barra inferior:** La parte inferior de varias actividades está ocupada por un Fragment que permite la navegabilidad entre ellas. Consiste en una barra horizontal con cinco iconos, de los cuales cada uno dirige a una actividad distinta. Estas son, en este orden: pantalla inicial, listar tickets, añadir tickets, VACÍO y ver perfil de usuario. Por tanto, esas actividades son también las que incluyen este Fragment.

* **Lista de tickets:** Se mostrará en la pantalla los tickets, que cumplan con las condiciones de los filtros. Además, la pantalla de lista de tickets tendrá un scrollview con previsualizaciones de estos, que al clicarlas, se expanderán y mostrarán toda la información del ticket. Filtros y lista de tickets son dos fragments que se mostrarán en una misma pantalla cuando el dispositivo sea una tablet y se pueda aprovechar el espacio.  

* **Filtros:** En la pantalla _tickets filter_ se podrán filtrar los tickets por diferentes criterios. Esta lista con los filtros es un fragment.

* **Añadir Ticket:** Se muestra por pantalla una sección para crear una categoría asignada al ticket que se va a escanear en la imagen.

* **Pantalla de perfil de usuario:** existen dos fragments:
  - Un Fragment (A)  muestra los datos del usuario junto a la opción para visualizar sus contactos.
  - Otro Fragment (B) muestra los tickets que el propio usuario ha registrado en la aplicación. Si el perfil no fuese el del usuario actual, no se mostraría.
En caso de que la pantalla estuviese en modo apaisado (horizontal), el Fragment A se mostrará a la izquierda y el Fragment B a la derecha. Si no se mostrase B, el Fragment A aparecería centrado en pantalla.
