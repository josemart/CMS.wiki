Resulta muy práctico conocer algunos comandos básicos que podemos ejecutar en todo momento, para realizar ciertas operaciones de manera rápida y eficiente.

# 1) Acceso **root**
## Para realizar ciertos procesos, cómo por ejemplo la instalación de aplicaciones. En algunos casos vamos a tener que usar el comando **sudo**, el cual nos confiere permisos de administrador del sistema y nos solicita siempre nuestra contraseña para poder ejecutarse.
### El comando **sudo** siempre inicia la linea de comandos a ejecutar.

# 2) **Cd**

## Cd (de change directory o cambiar directorio), es como su nombre lo indica el comando que necesitarás para acceder a una ruta distinta de la que te encuentras. 
## Por ejemplo, si estas en el directorio /home y deseas acceder a /home/ejercicios, seria:
                 **$ cd /home/ejercicios**
## Si estás en /home/ejercicios y deseas subir un nivel (es decir ir al directorio /home), ejecutas:
                ** $ cd ..**

## Cd seguido de una ruta, se usa para ubicarse en un directorio especifico.Ejemplo:
                **cd /documentos**
## Si solo escribimos cd vamos al directorio Home o Carpeta Personal.

# **3) Ls**
## Ls (de listar), permite listar el contenido de un directorio o fichero. La sintaxis es:
            ** $ ls /home/directorio**

## El comando ls tiene varias opciones que permiten organizar la salida, lo que resulta particularmente útil cuando es muy grande. Por ejemplo, puedes usar 
-a para mostrar los archivos ocultos y -l para mostrar los usuarios, permisos y la fecha de los archivos. 
## Así como para todos los comandos Linux, estas opciones pueden combinarse, terminando en algo como:
             **$ ls -la /home/directorio**

# **4) Mkdir**

## Mkdir (de make directory o crear directorio), crea un directorio nuevo tomando en cuenta la ubicación actual. Por ejemplo, si estas en /home y deseas crear el directorio ejercicios, sería:
$ mkdir /home/ejercicios

## Mkdir tiene una opción bastante útil que permite crear un árbol de directorios completo que no existe. Para eso usamos la opción -p:
$ mkdir -p /home/ejercicios/prueba/uno/dos/tres




