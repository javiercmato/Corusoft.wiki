- **Menú en la barra inferior:** La parte inferior de varias actividades está ocupada por un Fragment que permite la navegabilidad entre ellas. Consiste en una barra horizontal con cinco iconos, de los cuales cada uno dirige a una actividad distinta. Estas son, en este orden: pantalla inicial, listar tickets, añadir tickets, VACÍO y ver perfil de usuario. Por tanto, esas actividades son también las que incluyen este Fragment.

* **Estadísticas:** En la landing page se mostrará una sección de estadísticas. Las estadísticas mostrarán de forma visual la información de diferentes tickets con diferentes criterios.

* **Filtros:** En la pantalla _tickets lister_ se podrán filtrar los tickets por diferentes diferentes criterios.

* **Lista de tickets:** Se mostrará en la pantalla los tickets, que cumplan con las condiciones de los filtros. Filtros y lista de tickets son dos fragments que se mostrarán en una misma pantalla cuando el dispositivo sea una tablet y se pueda aprovechar el espacio.

* **Log-in y sign-up:** Logo, campos de texto y botones. En vertical, se mostrará como en las vistas ux, mientras que en horizontal se puede aprovechar más la pantalla y poner por ejemplo el logo en el lado izquierdo y campos de texto y botones en el derecho.

* **Añadir Ticket:** Se muestra por pantalla una sección para crear una categoría asignada al ticket que se va a escanear en la imagen.
* **Pantalla de perfil de usuario:** existen dos fragments:
  - Un Fragment (A)  muestra los datos del usuario junto a la opción para visualizar sus contactos.
  - Otro Fragment (B) muestra los tickets que el propio usuario ha registrado en la aplicación. Si el perfil no fuese el del usuario actual, no se mostraría.
En caso de que la pantalla estuviese en modo apaisado (horizontal), el Fragment A se mostrará a la izquierda y el Fragment B a la derecha. Si no se mostrase B, el Fragment A aparecería centrado en pantalla.
