# **Componentes:**


* * **Actividad de login:** el objetivo es facilitar el inicio de sesión del usuario con sus credenciales correspondientes. Da acceso a la pantalla inicial y a la de sign-up.

* **Actividad de sign-up:** el objetivo es facilitar el registro de un nuevo usuario, almacenando nombre, apellido, nombre de usuario, correo electrónico y contraseña. Da acceso a la pantalla de login y a la pantalla inicial.

* **Actividad de ver pantalla inicial:** el objetivo de esta actividad es proporcionar de un vistazo rápido información clara sobre los gastos, tanto el total como en diferentes periodos de tiempo. Además, proporciona acceso a las actividades de añadir tickets, listar tickets y ver perfil de usuario mediante el elemento común a varias pantallas de la barra de menú en la parte inferior de la pantalla.

* **Actividad de añadir tickets:** el objetivo es permitir al usuario añadir los tickets a la app. Proporciona un botón que abre la cámara del móvil para escanear el ticket, un selector para indicar a qué categoría pertenece el ticket y un botón para guardarlo. Comparte con la actividad anterior la barra inferior desde la que se puede acceder a la pantalla inicial, listar tickets, añadir una categoría customizada y ver perfil de usuario.

* **Actividad de añadir una categoría customizada:** el propósito de esta actividad es ofrecer al usuario la posibilidad de seleccionar una categoría al guardar un ticket, sobre la cual podrá editar la máxima cantidad de dinero que quiere gastar en ella.

* **Actividad de listar tickets:** el propósito de esta actividad es mostrar al usuario un listado con previsualizaciones de cada uno de sus tickets, con el nombre del comercio y una breve descripción. También existe la posibilidad de filtrar los tickets por una serie de criterios. Además, a través del botón “+”, situado en la esquina inferior derecha de la página, se ofrece la opción de añadir un nuevo ticket, redirigiendo al usuario a la actividad correspondiente.

* **Actividad de ver perfil usuario:** esta actividad tiene como objetivo ofrecer una visualización de las principales características del usuario: nombre de pila, nombre en la aplicación y sus últimos tickets escaneados.  Comparte el mismo Fragment que las actividades anteriores, por lo que tiene acceso a las actividades de ver la pantalla inicial, añadir tickets y listar tickets.