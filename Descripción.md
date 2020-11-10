# Detectando Virus 📤📥

## Descripción. 📃
Nuestro proyecto Detectando Virus está diseñado para usuarios que desean detectar en sus archivos la presencia de algún archivo malicioso. Este software le permite al cliente poder conectarse a un servidor, este le envía una lista de firmas que son consideradas peligrosas. El cliente al tener sus archivos, compara las firmas de estos con las firmas que le envía el servidor. Si alguna firma es detectada e estos archivos entonces el archivo es movido a un directorio aparte para que no contagie a los otros archivos del virus. El cliente envía la información de la firma detectada al servidor para que este lleve el control de estas detecciones.


## Esquema de base de Datos

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/esquema.png)

## Detalles del funcionamiento de la aplicación.

Lo primero que se debe realizar para el funcionamiento de la aplicación es ejecutar el servidor especificamente la clase "Server" o bien darle ejecutar al proyecto "Servidor" el  cual nos despliega la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/8C.png)

Debemos indicar la ip de nuestro servidor, o bien si deseamos correrlo de manera local ya sea para pruebas o algún otro uso local ingresamos la palabra "localhost". Podemos utilizar la ventana de comandos para verificar la IP. Si utilizamos Windows podemos ver la IP mediante el comando "ipconfig".

Al confirmar el medio de comunicación se muestra la pantalla siguiente:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/1.png)

Debemos agregar los clientes a los que le daremos almacenamiento en nuestro servidor. Por lo tanto, presionamos "Crear usuario". La misma nos despliega otra pantalla en la que registramos el cliente y seleccionamos la carpeta en donde se almacenarán los archivos de ese cliente en específico, una vez seleccionada la carpeta, el nombre y contraseña, podemos presionar el botón de registrar, para guardarlos datos. Podemos registrar los clientes que queramos. 

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/2.png)

En el lado del Cliente, debemos ejecutar la clase "Client" o bien ejecutar todo el proyecto "Cliente" la cual nos despliega la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/7C.png)

En esta debemos indicar la IP del servidor, la misma que el servidor digita en su ventana. Al pulsar "OK" se nos muestra la siguiente pantalla:

![](https://github.com/jose0497/Entregable1Investigacion/blob/master/3C.png)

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
