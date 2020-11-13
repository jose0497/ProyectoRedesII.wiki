# 🦠 Detectando Virus 🦠

## Descripción. 📃
Nuestro proyecto Detectando Virus está diseñado para usuarios que desean detectar en sus archivos la presencia de algún archivo malicioso. Este software le permite al cliente poder conectarse a un servidor, este le envía una lista de firmas que son consideradas peligrosas. El cliente al tener sus archivos, compara las firmas de estos con las firmas que le envía el servidor. Si alguna firma es detectada e estos archivos entonces el archivo es movido a un directorio aparte para que no contagie a los otros archivos del virus. El cliente envía la información de la firma detectada al servidor para que este lleve el control de estas detecciones.


## Esquema de base de Datos

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/Diag.PNG)

## Detalles del funcionamiento de la aplicación.

Lo primero que se debe realizar para el funcionamiento de la aplicación es ejecutar el servidor específicamente la clase "Server" o el cual nos despliega la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/serverPrincipal.PNG)

De esta manera el servidor ya estará corriendo en nuestro sistema, esperando cualquier petición de un cliente para aceptarlo y quedar pendiente a las peticiones deseadas por el cliente. 

Otra de las funcionalidades del servidor es poder ver los registros de archivos detectados como potencialmente peligrosos por parte de los clientes, para ellos debe presionar el botón "VER DETECCIONES" y se desplegará la siguiente ventana:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/serverDetecciones.PNG)

De esta manera se mostrará el nombre del cliente, el archivo detectado como peligros y finalmente se muestran los hash de cada archivo.

En el lado del Cliente, debemos ejecutar la clase "Client" la cual nos despliega la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientPrincipal.PNG)

En esta ventana podemos realizar las distintas funcionalidades del cliente como registrarnos en el servidor, escanear nuestro equipo para encontrar algunos archivos peligrosos o infectados y finalmente se podrá indicar una fecha y hora específica para escanear nuestro equipo.

Como paso numero uno debemos presionar el botón "INGRESAR". Al pulsarlo se nos muestra la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientIngresar2.PNG)

Se nos desplegará un espacio en el cual debemos ingresar nuestro nombre y la IP que se usaran para registrarnos y comunicarnos con el servidor. Una vez que ingresemos los datos pulsamos "Aceptar".

Una vez que nos registramos en el servidor, pasamos al paso dos en donde podremos escanear nuestro equipo, para ello presionamos el botón "ESCANEAR AHORA" el cual permitirá escanear de manera automática nuestro equipo.

Si queremos escanear nuestro dispositivo en una determinada fecha y hora presionamos "PROGRAMAR", el cual nos despliega el siguiente espacio:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientProgramar.PNG)

En este espacio, debemos ingresar la fecha y la hora en la que deseamos que empiece la revisión del sistema, una vez que completamos estos espacios pulsamos el botón "Aceptar" de esta manera nuestro sistema queda configurado para escanear nuestro equipo en una determinada fecha.

Las siguientes dos imágenes muestran como el cliente interactúa con el servidor, para ello se muestran mensajes en la pantalla. Por otra parte le permite al usuario identificar que se detectó algún archivo malicioso o si por el contrario su equipo está libre de infecciones.

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientDetectado.PNG)

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientNoDetectado.PNG)

## Referencia consultada

https://stackoverflow.com/questions/49742217/python-socket-threading-tkinter-how-to-know-the-message-sender