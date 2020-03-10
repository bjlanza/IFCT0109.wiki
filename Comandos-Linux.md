## Tabla de Contenidos
- [Tabla de Contenidos](#tabla-de-contenidos)
- [sudo](#sudo)
  * [su](#su)
- [Cheatsheets](#cheatsheets)
- [Comandos de Ayuda](#comandos-de-ayuda)
  * [man](#man)
    + [Recrear base de datos de manuales](#recrear-base-de-datos-de-manuales)
  * [help](#help)
  * [info](#info)
  * [history](#history)
- [Comandos de Información](#comandos-de-informaci-n)
  * [more](#more)
  * [less](#less)
  * [head](#head)
  * [tail](#tail)
- [Comandos de navegación por el sistema de ficheros](#comandos-de-navegaci-n-por-el-sistema-de-ficheros)
  * [cd](#cd)
    + [Casos especiales](#casos-especiales)
  * [ls](#ls)
  * [pwd](#pwd)
  * [tree](#tree)
- [Comandos relativos a la gestión de la máquina](#comandos-relativos-a-la-gesti-n-de-la-m-quina)
  * [uname](#uname)
  * [shutdown](#shutdown)
  * [halt](#halt)
  * [reboot](#reboot)
  * [uptime](#uptime)
- [Comandos de edición de ficheros y carpetas](#comandos-de-edici-n-de-ficheros-y-carpetas)
  * [mv](#mv)
  * [cp](#cp)
  * [rm](#rm)
  * [mkdir](#mkdir)
  * [rmdir](#rmdir)
  * [touch](#touch)
  * [ln](#ln)
- [Comandos mostrar información](#comandos-mostrar-informaci-n)
  * [cat](#cat)
  * [tac](#tac)
  * [echo](#echo)
  * [stat](#stat)
  * [diff](#diff)
- [Comandos de búsqueda](#comandos-de-b-squeda)
  * [locate](#locate)
  * [find](#find)
- [Comandos relativos a aplicaciones](#comandos-relativos-a-aplicaciones)
  * [which](#which)
  * [whereis](#whereis)
  * [apt](#apt)
    + [update](#update)
    + [upgrade](#upgrade)
    + [install](#install)
    + [remove](#remove)
    + [purge](#purge)
    + [list](#list)
    + [+Info](#-info)
- [Comandos relativos a permisos](#comandos-relativos-a-permisos)
  * [chmod](#chmod)
    + [Permisos octales](#permisos-octales)
    + [+Info](#-info-1)
  * [chown](#chown)
- [Comandos de rendimiento - gestión de procesos](#comandos-de-rendimiento---gesti-n-de-procesos)
  * [top](#top)
  * [ps](#ps)
  * [Jobs](#jobs)
  * [kill](#kill)
  * [pstree](#pstree)
  * [crontab](#crontab)
- [Comandos utilidades](#comandos-utilidades)
  * [wc](#wc)
- [Comandos relativos a la gestión de usuarios](#comandos-relativos-a-la-gesti-n-de-usuarios)
  * [id](#id)
  * [w](#w)
  * [who](#who)
  * [whoaim](#whoaim)
  * [useradd](#useradd)
- [Comandos relativos a redes](#comandos-relativos-a-redes)
  * [hostname](#hostname)
  * [ping](#ping)
  * [ifconfig](#ifconfig)
  * [netstat](#netstat)
  * [wget](#wget)
  * [curl](#curl)
- [Editores de texto](#editores-de-texto)
  * [Gedit](#gedit)
  * [Nano](#nano)
  * [Vim](#vim)
- [Comandos criptografía](#comandos-criptograf-a)
  * [md5sum](#md5sum)
  * [sha256sum](#sha256sum)
    + [Argumentos](#argumentos)
    + [Sintaxis](#sintaxis)
    + [Quiere saber más](#quiere-saber-m-s)
- [Grep](#grep)
- [Gestión de terminales](#gesti-n-de-terminales)
  * [tellinit](#tellinit)
- [Otros comandos](#otros-comandos)
  * [Volcado de datos de terminal](#volcado-de-datos-de-terminal)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## sudo

Superuser do. Ejecuta los comandos posteriores como administrador. Hay que tener especial cuidado con este comando

Identificarse como root.
```console
sudo -i
```

### su

Cambia el usuario actual a superusuario

## Cheatsheets
* [Linux Training Academy](https://www.linuxtrainingacademy.com/linux-commands-cheat-sheet/)
* [Cheatography](https://cheatography.com/davechild/cheat-sheets/linux-command-line/)

## Comandos de Ayuda

### man
Ejecuta el manual del comando proporcionado como argumento.

```console
man top
```
**Para salir pulsar **q****

**Para visualizar un manual en el entorno gráfico.**
```console
yelp man:cat
```

Si se desea añadir man en diferentes lenguajes podemos consultar el procedimiento descrito en:
[https://askubuntu.com/questions/1113648/linux-man-pages-in-different-languages](https://askubuntu.com/questions/1113648/linux-man-pages-in-different-languages)

#### Recrear base de datos de manuales
```console
sudo mandb -c
```

### help

La mayoría de los comandos tienen un argumento para mostrar su ayuda.
Para ello existe el argumento extendido **--help** y a veces su versión corta **-h**.

```console
 cp --help
```

### info

Ayuda GNU, contiene hipervínculos para navegar aunque esta un poco más desestructurada.

```console
 info comando
```

### history

Comando que recupera el historial de comandos introducidos.

```console
 history
```
Borrar historial de history
```console
 history -c
```
Ejecutar un comando listado en history. 
```console
 !21
```

Nota:
**Si ejecutamos un comando con un espacio delante no se almacena en el historial de history**

## Comandos de Información
### more
Muestra un fichero en el terminal. Opciones limitadas de navegación.
Sintaxis
more [opciones] nombre_archivo

```console
 more -c fichero.txt
```

**Opciones:**
**-c:** Limpia la pantalla antes de mostrar el archivo.
**-e:** Salir inmediatamente después de escribir la última línea del último archivo en la lista de argumentos.
**-n:** Especifica cuántas líneas se muestran en la pantalla para un archivo dado.
**+n:** Inicia el archivo desde la línea del número dado. 

### less

El comando less se usa para mostrar texto en la pantalla del terminal. Sólo muestra el texto del archivo dado. No se puede editar o manipular el texto. Para mostrar el archivo desde la línea especificada, se introduce el número de línea seguido de dos puntos (:). Permite el movimiento hacia adelante y hacia detrás en la navegación del archivo.

Sintaxis:
less [opciones] nombre_de_archivo


```console
 less -3 fichero1.txt
```

Opciones:

* **-c:** Limpia la pantalla antes de mostrar.
* **+n:** Inicia el archivo desde el número dado.
* **:p :**Examina el archivo previo en la lista de línea de comandos.
* **:d :**Elimina el archivo actual de la lista de archivos.

### head
Muestra las primeras líneas de un fichero. Por defecto las 10 primeras.
```console
 head fichero
```

### tail
Muestra las últimas líneas de un fichero. Por defecto las 10 últimas.
```console
 tail fichero
```
Para que el fichero se actualice para cada cambio podemos utilizar la opción -f (follow)
```console
 tail -f fichero
```

**+Info**
[https://www.computerhope.com/unix/utail.htm](https://www.computerhope.com/unix/utail.htm)

## Comandos de navegación por el sistema de ficheros

### cd

Cambia al directorio especificado.

```console
 cd /directorio/subdirectorio/
```

#### Casos especiales

Ir al directorio raíz
```console
 cd /
```

**Cambiar subir un nivel en el árbol de directorios**
```console
 cd ..
```

**Cambiar al directorio HOME (/home/nombredeusuario/)**
```console
 cd
```
o
```console
 cd $HOME
```

**Volver al directorio anterior.**
Vuelve a la ruta anterior en la que nos encontrábamos

```console
 cd -
```

### ls
Lista los archivos y directorios contenidos en el directorio en el que se ejecuta el comando.

Argumentos habituales:
* **-l**: Muestra los resultados como un listado
* **-a**: Muestra todos los resultados incluyendo aquellos archivos y directorios ocultos

```console
 ls -la
```

### pwd
**Print working directory**
Imprime en consola el directorio actual.

```console
 bjlanza@kali:~$ pwd
/home/bjlanza/

```

### tree
Muestra el árbol de directorios desde el directorio donde se ejecuta.
No viene por defecto instalado en Kali Linux.

Instalación
```console
 sudo apt install tree
```
```console
 tree -L 1
```

![tree_info](https://user-images.githubusercontent.com/4384524/76253267-a98e5200-624a-11ea-95d4-182b6f308029.png)


## Comandos relativos a la gestión de la máquina

### uname

Muestra información sobre el sistema operativo.

```console
 sudo uname -a
```

### shutdown
Para apagar la máquina.
```console
 sudo shutdown -h now
```

### halt
Alias del comando  sudo shutdown -h now
```console
 sudo halt
```

### reboot
Reinicia la maquina.
```console
 sudo reboot now
```

### uptime
Muestra información sobre el tiempo que la maquina lleva encendida. **También muestra información la carga de de los procesadores. (Load Average)**

```console
 sudo uptime
```
![info_uptime](https://user-images.githubusercontent.com/4384524/76326018-510d9200-62e8-11ea-9c40-6b69ed25d7fc.png)

## Comandos de edición de ficheros y carpetas
### mv
Mueve un fichero de una localización a otra. También sirve para renombrar un fichero.

```console
 mv archivoamover /ruta/destino/nombrecopia
```

### cp
Copia los ficheros o directorios indicados en la ruta proporcionada.

```console
 cp ficheroacopiar /ruta/fichero/copiafichero
```

### rm
Remover o Borrar. Borra el fichero o directorio indicado.

```console
 rm fichero
```

Para borrar un directorio podemos hacerlo con el comando rm pero debemos indicar que lo haga recursivo (-r), lo que borrara todos los ficheros contenidos en el directorio y para evitar problemas de permisos forzar el borrado (-f).
Si queremos que nos pregunte para cada fichero indicamos el modo info (-i).

```console
 rm /directorio/ -rf
```

### mkdir
Make Directory. Crea un directorio con el nombre proporcionado en la ruta especificada.

```console
 mkdir nombredirectorio
```

```console
 mkdir /home/Kali/pruebas/
```

### rmdir

Remove directory. Borra un directorio.

```console
 rmdir nombredirectorio
```

### touch
Crea un fichero con el nombre proporcionado
```console
touch nombrefichero
```

**Opciones**  

* -t: Modifica la fecha de creación a la fecha proporcionada

```console
 touch -t 202003041220:22
```
### ln
Crea enlaces (accesos directos)
Los enlaces pueden ser hard o soft. Si son hard crea una copia referenciada completa del fichero. Si son soft crea un enlace símbolico que apunta a la localización del fichero. Si el fichero referenciado cambia de localización el enlace se "rompe".

Ejemplo de creación de un enlace simbólico.
```console
 ln -s /etc/init.d acceso_a_init.d
```

[Diferencias entre soft y hard links](https://www.moreofless.co.uk/linux-difference-soft-symbolic-link-and-hard-link/)Diferencias entre soft y hard links

## Comandos mostrar información

### cat
Concatenar. El comando cat concatena archivos y los muestra en el salida estándar.

Sintaxis

cat [OPCIONES] [ARCHIVO]...

```console
 cat fichero
```

**Opciones**  
* **-A:** Mostrar todo.
* **-b:** Omitir los números de línea para los espacios en blanco en el salida.
* **-e:** Un carácter $ se mostrará al final de cada línea anterior a una nueva línea.
* **-E:** Muestra un $ (símbolo del dólar) al final de cada línea.
* **-n:** Numera todas las líneas en el salida.
* **-s:** Si el salida tiene múltiples líneas vacías las sustituye con una única línea vacía.
* **-T:** Muestra los caracteres de tabulación en el salida.
* **-v:** Los caracteres no mostrados (con la excepción de tabuladores, nuevas líneas y saltos de página) se muestran. 

**Crear un fichero nuevo o sobrescribir un fichero existente.**
```console
 cat>fichero1.txt
```

**Añadir contenido a un fichero.**
```console
 cat>>fichero1.txt
```
**Para concatenar varios ficheros.**
```console
 cat>>fichero1.txt fichero2.txt
```
**Concatenar 2 ficheros y mostrarlos mediante less.**
```console
 cat>>fichero1.txt fichero2.txt | less
```

**Concatenar 2 ficheros y mostrarlos mediante less.**
```console
 cat fichero1.txt fichero2.txt | less
```

**Concatenar 2 ficheros y añadirlos a un tercero.**
```console
 cat fichero1.txt fichero2.txt >>fichero3.txt
```

### tac

```console
 tac fichero
```

### echo
Muestra en terminal el objeto proporcionado, normalmente una variable.

```console
 echo $PS1
```

### stat

Muestra información de las estadísticas de un archivo.

```console
 stat nombre de fichero
```
![stats_info](https://user-images.githubusercontent.com/4384524/76252702-8911c800-6249-11ea-87ab-11d9624925b3.png)

### diff
Muestra las diferencias línea a línea entre dos ficheros.

```console
 diff fichero1 fichero2
```

## Comandos de búsqueda
### locate
Localiza consultando bases de registros del sistema donde se encuentran los ficheros. Por tanto hay que actualizar dichas bases de datos.

+Info
[https://www.howtoforge.com/linux-locate-command/](https://www.howtoforge.com/linux-locate-command/)

### find
El comando Find busca los archivos y carpetas que concuerden con los parámetros de búsqueda, pudiendo realizar acciones sobre dichos comandos.

**Opciones**
* **-iname**: Busca sin ser sensible a mayúsculas
* **-maxdepth**: Busca hasta el nivel de profundidad máximo definido (Ex: _-maxdepth 3_)
* **-type**: Busca ficheros o carpetas (Ex: _-type f)
* **-mtime**: Especifica un rango temporal de la creación del fichero (Ex: _-mtime -1)


**Ejemplos:**

**Borrar ficheros que se ajusten a un patrón de búsqueda.**
```console
 find . -maxdepth 1 -type f -iname "fichero?" -exec rm {} \;
```
**Buscar todos los archivos que contengan office, descartando aquellos mensajes que presenten denied **(al no poder entrar en dichos directorios) Los mensajes que se mostraban en el ouput de error pasarlos a la terminal normal.
```console
 sudo find / -type f -iname “*office*” 2>&1 | grep -v denied 
```
**Buscar archivos modificados En el último minuto.  **
```console
sudo find / -type f -mmin 
```
-mtime -1 (busca archivos modificados en 24h)
-mtime -3 (busca archivos modificados en 72h)


## Comandos relativos a aplicaciones

### which
Da la ruta donde se encuentra el binario de una aplicación.  
![info_which](https://user-images.githubusercontent.com/4384524/76329359-c0858080-62ec-11ea-8584-dff9e873aaa7.png)

### whereis
Muestra donde se encuentra los ficheros referentes a una aplicación.

![info_whereis](https://user-images.githubusercontent.com/4384524/76329450-e1e66c80-62ec-11ea-87ad-3ce71f5a6b8c.png)

### apt
Advance Package Tool - Herramienta avanzada de gestión de paquetes
Herramienta de gestión de paquetes que utilizan las distribuciones de la familia debian. En la mayoría de las veces necesitaremos permisos de administrador por lo que ejecutaremos sudo.

#### update
Descarga y actualiza la lista de paquetes disponibles en los repositorios configurados.

```console
 sudo apt update
```

#### upgrade

Actualiza los paquetes actualizables
```console
 sudo apt upgrade
```
**Para actualizar un paquete concreto, ejecutar:**

```console
 sudo apt upgrade paquete_aplicacion
```

#### install

Instala un paquete. Si tiene dependencias listadas también las instala.

```console
 sudo apt install paquete_aplicacion
```
#### remove
Elimina un paquete concreto.
```console
 sudo apt purge paquete_aplicacion
```

#### purge
Purga un paquete. Esto significa no solo borrar el paquete si no eliminar también todos los ficheros relacionados.
```console
 sudo apt purge paquete_aplicacion
```

#### list
Listar paquetes que cumplan con ciertos criterios.

**Listar todos los paquetes actualizables.**

```console
 sudo apt list --upgradable
```

**Listar los paquetes instalados.**
```console
 sudo apt list --installed
```

**Comprobar si una aplicación está instalada.**
```console
 sudo apt list --installed
```

#### +Info
Para más información
[https://codeburst.io/a-beginners-guide-to-using-apt-get-commands-in-linux-ubuntu-d5f102a56fc4](https://codeburst.io/a-beginners-guide-to-using-apt-get-commands-in-linux-ubuntu-d5f102a56fc4)

## Comandos relativos a permisos

### chmod

```console
 chmod +rwx fichero
```

```console
 chmod 777 fichero
```

#### Permisos octales
* 4-r (Read) - Permisos de lectura
* 2-w (Write) - Permisos de escritura
* 1-x (eXecution) - Permisos de ejecución

![permisos](https://user-images.githubusercontent.com/4384524/76332894-2f64d880-62f1-11ea-88d8-52d23228215d.jpg)

| Permisos | Binario | Nº | Definición |
| :---:   |     :---:  |   :---: |  :---: |
| ---  | 000 | 0  | sin acceso |
| --x  | 001 | 1  | ejecución |
| -w-  | 010 | 2  | escritura |
| -wx  | 011 | 3  | escritura y ejecución |
| r--  | 100 | 4  | lectura |
| r-x  | 101 | 5  | lectura y ejecución |
| rw-  | 110 | 6  | lectura y escritura |
| rwx  | 111 | 7  | lectura, escritura y ejecución |



#### +Info
[https://desarrolloweb.com/articulos/tutorial-comando-chmod.html](https://desarrolloweb.com/articulos/tutorial-comando-chmod.html)

### chown

Change Owner. Cambia el propietario de un fichero.

```console
 chown root fichero.txt
```

## Comandos de rendimiento - gestión de procesos

### top

```console
 top
```
![info_top](https://user-images.githubusercontent.com/4384524/76341981-17478600-62fe-11ea-936e-03ac43d74559.png)

**Para finalizar pulsar (control +c)**
Si se pulsa 1. Muestra información detallada para cada procesador.

**IMPORTANTE Load Average**
(0.45 0.17 0.12)  
Ultimo minuto | Últimos 5 minutos | Últimos 15 minutos

![info_top](https://user-images.githubusercontent.com/4384524/76341981-17478600-62fe-11ea-936e-03ac43d74559.png)

### ps

Muestra información de los procesos activos.

```console
 ps -aux
```
![info_psaux](https://user-images.githubusercontent.com/4384524/76342360-c7b58a00-62fe-11ea-8d73-80138992b7a1.png)

### Jobs
Muestra los comandos ejecutándose en segundo plano.
```console
 Jobs -l
```

### kill
Conocido como matar el proceso, finaliza el proceso con el pID proporcionado

```console
 kill 94848 -9
```

Para saber el id de un proceso realiza un ps -aux
```console
 ps -aux
```

### pstree
Muestra el árbol de ejecución de procesos.

```console
 pstree
```

### crontab
Programa que se encarga de ejecutar tareas periódicamente.
**Herramienta fundamental para un administrador.**

**+Info**
[https://www.redeszone.net/2017/01/09/utilizar-cron-crontab-linux-programar-tareas/](https://www.redeszone.net/2017/01/09/utilizar-cron-crontab-linux-programar-tareas/)


## Comandos utilidades

### wc
Word Count. Cuenta las apariciones. Usado en conjunción a otros comandos. La opción -l (lines) cuenta el número de líneas.

```console
 wc -l
```

## Comandos relativos a la gestión de usuarios

### id
Comando que muestra los grupos a los que pertenece nuestro usuario.

```console
id
```
![info_id](https://user-images.githubusercontent.com/4384524/76324090-d2aff080-62e5-11ea-9a8f-7403440f8ca6.png)

### w
who. Comando que muestra quien tiene abierta una sesión en la máquina.

```console
 w
```
  ![info_who](https://user-images.githubusercontent.com/4384524/76323906-9b414400-62e5-11ea-9672-40272c0189cf.png)

### who

Comando que muestra que sesión tenemos abierta como usuario.

```console
 who
```

### whoaim
Muestra el usuario con el que estamos conectados
```console
bjlanza@kali:~$ whoami
bjlanza
```

### useradd

Añadir usuario. Añade un usuario

```console
 sudo adduser <usuario>
``` 

**Opciones**
* **-c** ‘<comentario>’. Permite añadir un comentario al usuario, como puede ser su nombre real.
* **-d** <directorio>. Esta opción nos permite cambiar el directorio por defecto del usuario, que suele ser /home/<usuario>.
* **-e** <YYYYMMDD>. Permite seleccionar la fecha en la que la cuenta se deshabilitará. Debe introducirse en el formato indicado: añomesdía.
* **-f** <días>. Nos permite seleccionar el tiempo en días a partir de la fecha de expiración de la contraseña en la cual la cuenta se deshabilitará. Con un valor de -1, no lo hará.
* **-g** <grupo>. Permite añadir el usuario a un grupo. Debe existir con anterioridad para poder añadirlo. Podemos introducir el grupo por su nombre o por su ID.
* **-G** <grupos>. Similar a la opción anterior, pero permite introducir varios grupos separados por comas.
* **-m.** Crea el directorio del usuario si no existe.
* **-M.** No crea el directorio del usuario.
* **-n.** No crea un grupo privado para el usuario.
* **-r.** La cuenta se convierte en cuenta del sistema, con ID de usuario (UID) menor a 500 y sin directorio.
* **-p** <contraseña>. Establece una contraseña de usuario. Se puede crear posteriormente con el comando passwd <usuario>. Se encriptará con crypt.
* **-s** <shell>. Permite modificar la shell de inicio de sesión del usuario, por defecto /bin/bash.
* **-u** <UID>. Nos permite especificar la ID del usuario, debe ser mayor a 499 y única.
Fuente: https://eodos.net/gnu-linux/comando-adduser#.XmfF_EBFzIU

Ejemplos:

**Añadir usuario con comentario.**
```console
 sudo adduser -c "Borja Lanza, bjlanza@gmail.com" bjlanza
``` 

** Usermod

Modifica los atributos y parámetros de un usuario.

Modificar el directorio home de un usuario

```console
 sudo usermod -d /var/www/html/bjlanza bjlanza
``` 

Cambia la Shell de un usuario.
```console
 sudo usermod -s /bin/ksh bjlanza
``` 

## Comandos relativos a redes

### hostname
Muestra el nombre de la maquina en un entorno red.

```console
 hostname
```

### ping
Ejecuta un ping a la dirección IP especificada. En Linux el ping es continuo hasta que se cancele.

```console
 ping 192.168.1.255
```

### ifconfig
Muestra la información de los interfaces de red de la máquina. Actualmente este comando se ejecuta con otra sintaxis.

```console 
 ip a
```

![info_ipa](https://user-images.githubusercontent.com/4384524/76325738-f5db9f80-62e7-11ea-827f-bd8f27eac480.png)

### netstat
Muestra un informe detallado de las conexiones establecidas por la máquina. Especificando puerto y servicio.

```console
 netstat
```
  ![netstat_info](https://user-images.githubusercontent.com/4384524/76323375-ec9d0380-62e4-11ea-9557-8803f6d524e5.png)

### wget
Utilidad que descarga el contenido de la dirección proporcionada.

```console
 wget http://www.direccionweb.com
```

### curl
Utilidad que descarga el contenido de la dirección proporcionada.

```console
 curl http://www.direccionweb.com
```

## Editores de texto
### Gedit

Editor texto Linux
```console
 gedit fichero
```

### Nano

Nano es un editor de texto incorporado en las mayorías de las distribuciones de Linux.
Si el fichero que se indica no existe, nano lo crea.

```console
 nano fichero
```
![info_nano](https://user-images.githubusercontent.com/4384524/76323544-24a44680-62e5-11ea-9252-ace5b5483554.png)

Para salir presionar control + X.

### Vim
Editor de texto Linux.

## Comandos criptografía

### md5sum
Calcula y muestra el hash con el algoritmo md5 de un fichero. 

```console
 md5sum fichero
```
![info_md5](https://user-images.githubusercontent.com/4384524/76325159-4dc5d680-62e7-11ea-9ee8-2f4273978983.png)

### sha256sum

Calcula y muestra el hash con el algoritmo SHA 256.

```console
 md5sum fichero
```
![sha256_info](https://user-images.githubusercontent.com/4384524/76325187-56b6a800-62e7-11ea-982f-0fbe19ee0dec.png)

#### Argumentos

* ** -b, --binary:** Lee el fichero en binario.
* **-c, --check:** Lee el SHA256 sums del fichero y lo comprueba.
* **--tag:** Crea un checksum estilo BSD
* **-t, --text:** Lee el fichero en modo texto (por defecto)

#### Sintaxis
sha256sum [OPTION]... [FILE]…

#### Quiere saber más
[https://www.computerhope.com/unix/sha256sum.htm](https://www.computerhope.com/unix/sha256sum.htm)

## Grep

## Gestión de terminales

### tellinit

Cambia el RUNLEVEL del sistema

**Salir del entorno gráfico**
```console
Sudo telinit 3 
```

**Arrancar entorno gráfico**
```console
Sudo telinit 35
```

**+Info**
[https://www.computerhope.com/unix/telinit.htm](https://www.computerhope.com/unix/telinit.htm)


## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```