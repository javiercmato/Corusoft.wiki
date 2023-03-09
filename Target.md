# Usuarios objetivo
Nuestra aplicación está destinada a un público joven, usuarios de un dispositivo Android, dentro del rango de edades comprendido entre los 16-35 años, independientemente de su género y con un estatus socio-económico medio-bajo.
Creemos que este conjunto de la población puede ser un objetivo puesto que son los que más interesados están en gestionar y poder realizar un seguimiento de sus gastos diarios, tales como el dinero gastado en la compra de comida, ropa u otros bienes.

Consideramos que dichos usuarios con un nivel económico más limitado mostrarán mayor interés en el uso de nuestra aplicación gracias a que podrán detectar aquellos gastos que pueden considerar innecesarios y ayudarles a ahorrar dinero, beneficiando su economía personal.

# Estudio de mercado
Se han identificado multitud de aplicaciones que ofrecen funcionalidades similares a las nuestras. Nos hemos enfocado en dos aplicaciones concretas puesto que son las que mayor cantidad de descargas tienen en la Play Store, además de que ofrecen las funcionalidades que se consideran más relevantes a estudiar. A continuación se muestran las dos aplicaciones más populares:
## [EcoTicket](https://ecoticket.eco/)

![image](https://user-images.githubusercontent.com/72300062/220995584-aaa4cf26-b75a-41fa-8415-b938cc93722b.png)

-  Permite a los negocios digitalizar la emisión de tickets. Para ello cuentan con un software que se deben descargar los negocios para permitir a los clientes, que cuenten con una tarjeta EcoTicket, recibir su ticket digital.
- Con el lector de códigos de la tienda se escanea la tarjeta EcoTicket del teléfono del cliente, tras ello, recibirá en su cuenta su ticket digital. Permite eliminar el ticket físico directamente, ya que se envía el digital a la cuenta del usuario.
- Escanea cualquier ticket, recibo o garantía de papel.
- Adjunta desde el dispositivo tickets, facturas o recibos que tenga guardados.

***

## [Money Lover](https://moneylover.me/)

![image](https://user-images.githubusercontent.com/72300062/221001411-437434f5-a2e3-4797-a325-5c56738ddbbb.png)
![image](https://user-images.githubusercontent.com/72300062/221001463-ee244a19-9549-4f36-a51e-4b64782eb769.png)
![image](https://user-images.githubusercontent.com/72300062/221001522-7b5c1c7b-c6dd-4422-a991-ab03dee87825.png)


Funciones destacadas de MoneyLover
- Múltiples dispositivos sincronizados con la misma cuenta.

- Escanear recibo, para autoprocesarlos y organizarlos.

- Administra deudas, préstamos e ingresos/gastos.

- Permite realizar un proceso de ahorro para alcanzar unos objetivos financieros marcados.

- Permite cambiar el tipo de moneda.

- Recepción de notificaciones en facturas y transacciones recurrentes antes de la fecha de vencimiento.

- Permite organizar en categorías los gastos, para saber cuanto dinero se gasta/ingresa en cada uno de ellos y sus porcentajes en base a gráficas.

# Arquitectura de alto nivel
![Arquitectura-APM](https://user-images.githubusercontent.com/78744747/220900257-a8238bc5-e140-4e66-994a-8ca40d0ac823.png)
La arquitectura consta de dos módulos: el frontend y el backend, basado en una arquitectura en capas construída con Spring Boot.
En el frontend se hará uso de la propia API de Android para el acceso a sensores, cámara, etc. También se harán llamadas a las APIs de terceros que se hayan identificado previamente, así como la llamada al backend.
En el backend estarán los subsistemas encargados de la gestión de usuarios, tickets y generación de estadísticas.
El backend se encapsulará dentro de un contenedor Docker para facilitar el acceso y el desarrollo entre los miembros del equipo, permitiendo ejecutarlo todos con la misma configuración, así como realizar un despliegue rápido de la aplicación.
