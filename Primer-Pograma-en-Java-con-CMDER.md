# INTRODUCCIÓN A GIT
## Creación del Programa en Java

**1. Crear la carpeta donde se trabajará (carpeta raíz).**

Crear una nueva carpeta donde se almacenarán todos los archivos.

     mkdir ruta/CarpetaTrabajo 

Comprobar estar dentro de la carpeta creada

     pwd //Esto devuelve la ruta en la que te encuentras

Si no estás dentro de la carpeta, puedes ir a ella con cd

     cd user/Carpeta/Carpeta/CarpetaTrabajo/
     //O también puedes abrir la carpeta en el explorador de archivos y arrastrarla para que se escriba la ruta

**2.- Crear el archivo .Java para programar**

Usar el comando vim para editar el codigo que contiene el archivo (si no existe, lo crea)

     vim programa.java

Se abrirá el modo vim. Para realizar diferentes acciones, hay diferentes comandos:

1. i <- Para insertar contenido, como el código.

2. :qw<- Para guardar los cambios y salir.

3. :q <- Para salir sin guardar cambios.

4. esc <- Para salir del modo instertar y ponerse en la consola.

**3.- Una vez ya creado el archivo, toca comprobar la sintaxis, compilar y ejecutar**

     cat programa.java //Para comprobar (mostrará el contenido del archivo)
    
     javac programa.java //Para compilar

     java programa //Para ejecutar (Se pone sin la extensión)   