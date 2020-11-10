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

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientDetectado.PNG)
![](https://github.com/jose0497/Entregable1Investigacion/blob/master/clientNoDetectado.PNG)


En esta pantalla anterior debemos indicar el nombre de usuario y contraseña para validar si existe ese usuario en el servidor. Si existe se muestra la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/menu.png)

En esta pantalla anterior podemos elegir si subimos un archivo al servidor o si vemos los archivos que ya hemos subido. Si elegimos "Subir archivo" nos muestra la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/5C.png)

En esta pantalla elegimos el archivo que queremos subir al servidor y presionamos el botón "Subir" para que ese archivo viaje al servidor y se aloje en nuestra carpeta, debemos esperar a que se realice el envío, por lo que debemos esperar que el sistemas nos notifique, para asegurarnos que se suba correctamente.

Por otra parte, si presionamos la opción de "Ver Archivos Subidos", se nos mostrará la siguiente pantalla en la que nos aparecen todos los archivos que anteriormente hemos enviado al servidor. Podemos elegir uno de ellos y darle descargar y este se nos guardará en la carpeta de nuestro proyecto cliente, debemos esperar a que el sistema nos indique que se descargo en archivo correctamente.

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/6C.png)

Finalmente, el cliente tiene la opción de poder elegir una carpeta fija en la cual va a poder agregar los archivos que desea a lojar en el servidor, por lo que no deberá elegir el archivo que desea subir, nada más lo agrega a esta carpeta. Otra de las ventajas que se rescatan de esta carpeta es que el cliente puede elimar los archivos de la carpeta y dirrectamente se elimina en el servidor.

Cabe aclarar que esta carpeta al ser fija no se debe cambiar, si lo hace, la carpeta que selecciona sube todos los archivos que esta tiene y se eliminan actomáticamente los de la antigua carpeta.

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/seleccionarCarpetaCliente.png)

Cabe destacar que nuestra implementación se ejecutó con localhost, pero si se desea implementar en distintas máquinas debemos indicar la IP. Podemos utilizar la ventana de comandos para verificar la IP. Si utilizamos Windows podemos ver la IP mediante el comando "ipconfig".
