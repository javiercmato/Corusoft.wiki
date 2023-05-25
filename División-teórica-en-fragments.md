En Tickets Manager, se utilizan varios Fragments para construir la interfaz de usuario y proporcionar funcionalidades específicas. A continuación, se detallan los Fragments presentes en la aplicación:

## Menú en la barra inferior 
En la parte inferior de la aplicación, se encuentra un Fragment que proporciona una barra horizontal con cinco iconos. Cada icono dirige al usuario a una actividad distinta. Los iconos representan las siguientes acciones: pantalla inicial, listar tickets, escanear, añadir tickets y ver perfil de usuario. Este Fragment se encuentra presente en las actividades correspondientes a estas secciones.

## Lista de tickets
Este Fragment muestra en pantalla los tickets del usuario en forma de previsualizaciones. Al hacer clic en una de ellas, se expande y muestra toda la información del ticket correspondiente. En dispositivos tipo tablet, el Fragment de filtros y la lista de tickets se muestran en la misma pantalla, aprovechando el espacio disponible. En dispositivos móviles, el Fragment de filtros se encuentra en otra pantalla, a la cual se accede mediante el botón *Filters*.

## Filtros
En la pantalla _tickets filter_ se podrán filtrar los tickets por diferentes criterios. Esta lista con los filtros es otro fragment de nuestra aplicación.

## Añadir Ticket
Se muestra por pantalla una sección para crear una categoría asignada al ticket que se va a escanear en la imagen.

## Pantalla de perfil de usuario
Existen dos fragments:
  - Un Fragment (A)  muestra los datos del usuario junto a la opción para visualizar sus contactos.
  - Otro Fragment (B) muestra los tickets que el propio usuario ha registrado en la aplicación. Si el perfil no fuese el del usuario actual, no se mostraría.
En caso de que la pantalla estuviese en modo apaisado (horizontal), el Fragment A se mostrará a la izquierda y el Fragment B a la derecha. Si no se mostrase B, el Fragment A aparecería centrado en pantalla.

Estos Fragments se utilizan para construir la interfaz de usuario de Tickets Manager y brindar al usuario una experiencia fluida y eficiente al interactuar con la aplicación.
