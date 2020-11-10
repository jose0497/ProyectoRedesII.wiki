# Detectando Virus 📤📥

## Descripción. 📃
Nuestro proyecto FilesRepoJ&L está diseñado para usuarios que requieren almacenar archivos de manera remota con el fin de tenerlos en un lugar seguro y poder accesarlos cuando los necesitemos. Este software permite almacenar cualquier tipo de archivo en el servidor. Para que el servidor le de un lugar específico de almacenamiento a cada cliente es necesario que este servidor realice el registro correspondiente de cada cliente. Esto lo implementamos utilizando una base de datos MySQL y que está alojada en un servidor de la Universidad de Costa Rica. Una vez el servidor tenga los clientes registrados entonces el cliente ya puede hacer peticiones. El cliente debe iniciar con un nombre de usuario y contraseña dadas por el servidor. Seguidamente el cliente debe seleccionar el archivo a subir y el servidor se encargará de asignarle una carpeta para el debido almacenamiento. El cliente puede seguir subiendo archivos o bien solicitar al servidor determinado archivo para alguna manipulación.

Por otra parte se implementó una carpeta fija al cliente en donde a este se le permite elegir una carpeta y poder agregar los archivos que necesite alojar en el servidor, de esta manera se pretende que los clientes puedan agilizar el proceso de subida de los archivos y así garantizar mayor robustez de la aplicación.

## Historias de usuario.🧍‍♂️
**-Título:** Alojamientos de archivos.

**-Descripción:** como usuario quiero poder almacenar archivos de manera remota para mantenerlos en un lugar más seguro.

**------------------------------------------------------------------------------------------------------**

**-Título:** Alojamientos de archivos.

**-Descripción:** como usuario quiero poder almacenar archivos de manera remota para no cargar la memoria de mi máquina de manera excesiva.

**-----------------------------------------------------------------------------------------------------**

**-Título:** Recuperación de archivos.

**-Descripción:** como usuario quiero poder recuperar archivos de un servidor remoto para poder visualizarlos y manipularlos.

**------------------------------------------------------------------------------------------------------**

**-Título:** Vistas de archivos.

**-Descripción:** como usuario quiero poder visualizar mis archivos alojados en el servidor remoto para un control y verificación de los archivos existentes.

**------------------------------------------------------------------------------------------------------**

**-Título:** Seguridad de archivos.

**-Descripción:** como usuario quiero poder tener la confianza de que mis archivos están en un lugar seguro poder accesarlos en cualquier momento sin ningún problema.

**------------------------------------------------------------------------------------------------------**

**-Título:** Disponibilidad.

**-Descripción:** como usuario quiero poder accesar a mis archivos en cualquier momento sin ninguna distracción para utilizarlos exactamente en el momento que los necesito.

**--------------------------------------------------------------------------------------------------------**

**-Título:** Seguridad de datos.

**-Descripción:** como usuario quiero sentirme seguro de que los datos o la información que se le envie al servidor vaya encriptada, y de esta manera no ser víctima de alguna estafa.

**--------------------------------------------------------------------------------------------------------**

**-Título:** Tener una carpeta fija.

**-Descripción:** como usuario quiero tener una carpeta fija, en la que yo pueda agregar archivos a una carpeta y este me envíe de una vez esos archivos al servidor, ya que por tema de tiempo me es más sencillo de esta manera, y así no tener que estar accediendo a la plataforma para enviar mis archivos.

**--------------------------------------------------------------------------------------------------------**

**-Título:** Tener una carpeta fija y eliminar archivos.

**-Descripción:** como usuario quiero además de poder tener una carpeta fija y subir mis archivos, deseeo poder quitar archivos de ella y que de una vez se me borren en el servidor, de esta manera ahorrarme tiempo.

**--------------------------------------------------------------------------------------------------------**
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
