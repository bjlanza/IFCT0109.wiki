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
    + [Argumentos](#argumentos)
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
    + [purge](#purge)
- [Comandos relativos a permisos](#comandos-relativos-a-permisos)
  * [chmod](#chmod)
    + [Permisos octales](#permisos-octales)
- [Comandos de rendimiento - gestión de procesos](#comandos-de-rendimiento---gesti-n-de-procesos)
  * [top](#top)
  * [ps](#ps)
  * [kill](#kill)
- [Comandos utilidades](#comandos-utilidades)
  * [wc](#wc)
- [Comandos relativos a la gestión de usuarios](#comandos-relativos-a-la-gesti-n-de-usuarios)
  * [id](#id)
  * [w](#w)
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
- [Grep](#grep)
- [Gestión de terminales](#gesti-n-de-terminales)
  * [tellinit](#tellinit)
- [Otros comandos](#otros-comandos)
  * [Volcado de datos de terminal](#volcado-de-datos-de-terminal)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## sudo

Superuser do. Ejecuta los comandos posteriores como administrador. Hay que tener especial cuidado con este comando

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
Para salir pulsar **q**

Para visualizar un manual en el entorno gráfico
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
Para ello existe el argumento extendido **--help** y a veces su versión corta **-h**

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
Si ejecutamos un comando con un espacio delante no se almacena en el historial de history

## Comandos de Información
### more

### less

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

## Comandos de navegación por el sistema de ficheros

### cd

Cambia al directorio especificado

```console
 cd /directorio/subdirectorio/
```

#### Casos especiales

Cambiar subir un nivel en el árbol de directorios
```console
 cd ..
```

Cambiar al directorio HOME (/home/nombredeusuario/)
```console
 cd
```
o
```console
 cd $HOME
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
No viene por defecto instalado en Kali Linux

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

```console
 sudo shutdown -h now
```

### halt

```console
 sudo halt
```

### reboot

```console
 sudo reboot now
```

### uptime
Muestra

```console
 sudo uptime
```

## Comandos de edición de ficheros y carpetas
### mv
Mueve un fichero de una localización a otra. También sirve para renombrar un fichero.

```console
 mv archivoamover /ruta/destino/nombrecopia
```

### cp

### rm

### mkdir
Crea un directorio con el nombre proporcionado en la ruta especificada.

```console
 mkdir nombredirectorio
```

```console
 mkdir /home/Kali/pruebas/
```

### rmdir

```console
 rmdir nombredirectorio
```

### touch
Crea un fichero con el nombre proporcionado
```console
touch nombrefichero
```

#### Argumentos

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

### tac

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
Muestra las diferencias entre dos ficheros.

```console
 diff fichero1 fichero2
```

## Comandos de búsqueda
### locate

### find
El comando Find busca los archivos y carpetas que concuerden con los parámetros de búsqueda, pudiendo realizar acciones sobre dichos comandos.

**Argumentos**
* **-iname**: Busca sin ser sensible a mayúsculas
* **-maxdepth**: Busca hasta el nivel de profundidad máximo definido (Ex: _-maxdepth 3_)
* **-type**: Busca ficheros o carpetas (Ex: _-type f)
* **-mtime**: Especifica un rango temporal de la creación del fichero (Ex: _-mtime -1)

Borrar ficheros que se ajusten a un patrón de búsqueda
```console
 find . -maxdepth 1 -type f -iname "fichero?" -exec rm {} \;
```

## Comandos relativos a aplicaciones

### which

### whereis

### apt
Advance Package Tool - Herramienta avanzada de gestión de paquetes
Herramienta de gestión de paquetes que utilizan las distribuciones de la familia debian.

#### update
#### upgrade
#### install
#### purge
apt purge

## Comandos relativos a permisos

### chmod

#### Permisos octales
* 4-r (Read) - Permisos de lectura
* 2-w (Write) - Permisos de escritura
* 1-x (eXecution) - Permisos de ejecución

```console
 find . -maxdepth 1 -type f -iname "fichero?" -exec rm {} \;
```

drwx-w-r--

## Comandos de rendimiento - gestión de procesos

### top
```console
 top
```
**IMPORTANTE Load Average**

***

(0.45 0.17 0.12)

Ultimo minuto
Últimos 5 minutos
Últimos 15 minutos

### ps

Muestra información de los procesos activos

```console
 ps -aux
```

### kill
Conocido como matar el proceso, finaliza el proceso con el pID proporcionado

```console
 kill 94848 -9
```

Para saber el id de un proceso realiza un ps Aux
```console
 kill 94848 -9
```

## Comandos utilidades

### wc

```console
 wc
```

## Comandos relativos a la gestión de usuarios

### id

### w
who. Comando que muestra quien tiene abierta una sesión en la máquina.

### whoaim
Muestra el usuario con el que estamos conectados
```console
bjlanza@kali:~$ whoami
bjlanza
```

### useradd

## Comandos relativos a redes

### hostname

### ping

### ifconfig

### netstat

### wget

### curl

## Editores de texto
### Gedit

### Nano

### Vim

## Grep

## Gestión de terminales

### tellinit

## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```