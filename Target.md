# Usuarios objetivo
Nuestra aplicación está destinada a un público joven, usuarios de un dispositivo Android, dentro del rango de edades comprendido entre los 16-35 años, independientemente de su género y con un estatus socio-económico medio-bajo.
Creemos que este conjunto de la población puede ser un objetivo puesto que son los que más interesados están en gestionar y poder realizar un seguimiento de sus gastos diarios, tales como el dinero gastado en la compra de comida, ropa u otros bienes.

Consideramos que dichos usuarios con un nivel económico más limitado mostrarán mayor interés en el uso de nuestra aplicación gracias a que podrán detectar aquellos gastos que pueden considerar innecesarios y ayudarles a ahorrar dinero, beneficiando su economía personal.

# Estudio de mercado
Se han identificado multitud de aplicaciones que ofrecen funcionalidades similares a las nuestras. Nos hemos enfocado en dos aplicaciones concretas puesto que son las que mayor cantidad de descargas tienen en la Play Store:
* [EcoTicket](https://ecoticket.eco/)

* [Money Lover](https://play.google.com/store/apps/details?id=com.bookmark.money&hl=es_419&gl=US)

# Arquitectura de alto nivel
![Arquitectura-APM](https://user-images.githubusercontent.com/78744747/220900257-a8238bc5-e140-4e66-994a-8ca40d0ac823.png)
La arquitectura consta de dos módulos: el frontend y el backend, basado en una arquitectura en capas construída con Spring Boot.
En el frontend se hará uso de la propia API de Android para el acceso a sensores, cámara, etc. También se harán llamadas a las APIs de terceros que se hayan identificado previamente, así como la llamada al backend.
En el backend estarán los subsistemas encargados de la gestión de usuarios, tickets y generación de estadísticas.
El backend se encapsulará dentro de un contenedor Docker para facilitar el acceso y el desarrollo entre los miembros del equipo, permitiendo ejecutarlo todos con la misma configuración, así como realizar un despliegue rápido de la aplicación.
