## Necesidades de almacenamiento

En la aplicación Tickets Manager, existen diferentes necesidades de almacenamiento para garantizar el correcto funcionamiento y la persistencia de los datos. A continuación se detallan las diferentes categorías de datos y su método de almacenamiento:

- **Imágenes de los tickets (foto)**
  Las imágenes capturadas de los tickets se almacenan en el backend de la aplicación. Estas imágenes se guardan de manera segura para su posterior visualización y recuperación.

- **Tickets y sus datos**
  La información relacionada con los tickets, como la localización, la cantidad de dinero, la cantidad de artículos, entre otros, se almacena en el backend. Esto garantiza que los datos de los tickets estén disponibles y se puedan recuperar cuando sea necesario.

- **Contactos**
  Los contactos de los usuarios se almacenan en el backend de la aplicación. Esto permite mantener un registro de los contactos asociados a cada usuario y facilita la interacción y el intercambio de información entre los usuarios.

- **Credenciales de usuario (Registro)**
  Las credenciales de los usuarios, utilizadas durante el proceso de registro, se almacenan de forma segura en el backend. Esto asegura la confidencialidad y la protección de los datos de los usuarios.

- **Token de inicio de sesión (Login)**
  El token de inicio de sesión, utilizado para autenticar al usuario, se almacena en caché en el dispositivo del usuario. Esto permite mantener la sesión activa y agilizar el proceso de inicio de sesión en sucesivas ocasiones.

- **Preferencias del usuario (Categorías)**
  Las preferencias del usuario, como los criterios de gasto máximo establecidos por el usuario en una categoría, se almacenan en el backend. Estos datos se utilizan para personalizar la experiencia del usuario y proporcionar recomendaciones basadas en sus preferencias.

- **Datos compartidos (Tickets)**
  La información relacionada con la compartición de tickets entre dos usuarios se almacena en el backend. Esto permite compartir de forma segura y controlada la información de los tickets entre los usuarios autorizados.

En resumen, Tickets Manager utiliza el almacenamiento en el backend para guardar las imágenes de los tickets, los datos de los tickets, los contactos, las credenciales de los usuarios y la información relacionada con la compartición de tickets. Además, se utiliza el almacenamiento en caché para almacenar el token de inicio de sesión y se guardan las preferencias del usuario en el backend.
