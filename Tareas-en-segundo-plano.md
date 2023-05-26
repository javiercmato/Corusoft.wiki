### Consulta al backend de datos históricos para el cálculo de gráficas en la pantalla de landing

La Activity *Landing* realiza una consulta al backend para obtener los datos históricos necesarios para el cálculo de las gráficas. Para esto, se lanza una petición al backend y se espera la respuesta con los datos correspondientes. Una vez recibidos los datos, se utilizan en la generación de las gráficas. Dado que el proceso de representación gráfica puede llevar unos segundos, se realiza en una corrutina separada para evitar bloquear la interfaz de usuario.

### Consulta al backend para recibir la lista de tickets escaneados

En la Activity *MyTickets*, se realiza una consulta al backend para obtener la lista de tickets escaneados por el usuario. Esta consulta se realiza en segundo plano, lo que permite mantener la fluidez de la interfaz de usuario mientras se espera la respuesta del backend.

### Envío de credenciales en segundo plano durante el proceso de login/sign up

Durante el proceso de inicio de sesión o registro, las credenciales del usuario se envían al backend en segundo plano. Una vez enviadas, la aplicación espera la respuesta del backend para determinar si el login/sign up es correcto y si se debe permitir el acceso a la aplicación. 

### Consulta al backend para recibir la lista de contactos

La aplicación también realiza consultas al backend para obtener la lista de contactos asociados al usuario.
