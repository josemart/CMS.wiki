Resulta muy práctico conocer algunos comandos básicos que podemos ejecutar en todo momento, para realizar ciertas operaciones de manera rápida y eficiente.

# 1) Acceso **root**
###  Para realizar ciertos procesos, cómo por ejemplo la instalación de aplicaciones. En algunos casos vamos a tener que usar el comando **sudo**, el cual nos confiere permisos de administrador del sistema y nos solicita siempre nuestra contraseña para poder ejecutarse.
### El comando **sudo** siempre inicia la linea de comandos a ejecutar.

# 2) **Cd**

### Cd (de change directory o cambiar directorio), es como su nombre lo indica el comando que necesitarás para acceder a una ruta distinta de la que te encuentras. 
### Por ejemplo, si estas en el directorio /home y deseas acceder a /home/ejercicios, seria:
                 **$ cd /home/ejercicios**
### Si estás en /home/ejercicios y deseas subir un nivel (es decir ir al directorio /home), ejecutas:
                ** $ cd ..**

### Cd seguido de una ruta, se usa para ubicarse en un directorio especifico.Ejemplo:
                **cd /documentos**
### Si solo escribimos cd vamos al directorio Home o Carpeta Personal.

# **3) Ls**
###  Ls (de listar), permite listar el contenido de un directorio o fichero. La sintaxis es:
            ** $ ls /home/directorio**

 ### El comando ls tiene varias opciones que permiten organizar la salida, lo que resulta particularmente útil cuando es muy grande. Por ejemplo, puedes usar 
-a para mostrar los archivos ocultos y -l para mostrar los usuarios, permisos y la fecha de los archivos. 
### Así como para todos los comandos Linux, estas opciones pueden combinarse, terminando en algo como:
             **$ ls -la /home/directorio**

# **4) Mkdir**

### Mkdir (de make directory o crear directorio), crea un directorio nuevo tomando en cuenta la ubicación actual. Por ejemplo, si estas en /home y deseas crear el directorio ejercicios, sería:
$ mkdir /home/ejercicios

### Mkdir tiene una opción bastante útil que permite crear un árbol de directorios completo que no existe. Para eso usamos la opción -p:
        $ mkdir -p /home/ejercicios/prueba/uno/dos/tres

# **5) Cp**

### Cp (de copy o copiar), copia un archivo o directorio origen a un archivo o directorio destino. Por ejemplo, para copiar el archivo prueba.txt ubicado en /home a un directorio de respaldo, podemos usar:
	$ cp /home/prueba.txt /home/respaldo/prueba.txt

### En la sintaxis siempre se especifica primero el origen y luego el destino. Si indicamos un nombre de destino diferente, cp copiará el archivo o directorio con el nuevo nombre.
### El comando también cuenta con la opción -r que copia no sólo el directorio especificado sino todos sus directorios internos de forma recursiva. Suponiendo que deseamos hacer una copia del directorio /home/ejercicios que a su vez tiene las carpetas ejercicio1 y ejercicio2 en su interior, en lugar de ejecutar un comando para cada carpeta, ejecutamos:
	$ cp -r /home/ejercicios /home/respaldos/

**# 6) Mv**
### Mv (de move o mover), mueve un archivo a una ruta específica, y a diferencia de cp, lo elimina del origen finalizada la operación. Por ejemplo:
	$ mv /home/prueba.txt /home/respaldos/prueba2.txt

### Al igual que cp, en la sintaxis se especifica primero el origen y luego el destino. Si indicamos un nombre de destino diferente, mv moverá el archivo o directorio con el nuevo nombre.

**# 7) Rm ** (Este comando es muy peligroso, por lo tanto es importante que nos documentemos bien acerca de los efectos de estas opciones en nuestro sistema para así evitar consecuencias nefastas
### Rm (de remove o remover), es el comando necesario para borrar un archivo o directorio. Para borrar el archivo prueba.txt ubicado en /home, ejecutamos:
	$ rm /home/prueba.txt

### Este comando también presenta varias opciones. 
### La opción -r borra todos los archivos y directorios de forma recursiva. 
### Por otra parte, -f borra todo sin pedir confirmación.
###  Estas opciones pueden combinarse causando un borrado recursivo y sin confirmación del directorio que se especifique. Para realizar esto en el directorio respaldos ubicado en el /home, usamos:
	$ rm -fr /home/respaldos

**# 8) Pwd**
### Pwd (de print working directory o imprimir directorio de trabajo), es un conveniente comando que imprime nuestra ruta o ubicación al momento de ejecutarlo, así evitamos perdernos si estamos trabajando con múltiples directorios y carpetas. Su sintaxis seria:
        $ pwd

**# 9) Clear**
### Clear (de limpiar), es un sencillo comando que limpiara nuestra terminal por completo dejándola como recién abierta. Para ello ejecutamos:
       $ clear
### Como bonus les recomiendo utilizar man que muestra una documentación completa de todos los comandos. Para clear, por ejemplo:
       $ man clear





