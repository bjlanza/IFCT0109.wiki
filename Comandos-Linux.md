# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [Comandos terminal Linux (Bash)](#comandos-terminal-linux--bash-)
  * [Cheatsheets](#cheatsheets)
  * [Comandos de información](#comandos-de-informaci-n)
    + [Man (Manual)](#man--manual-)
    + [Help (Ayuda)](#help--ayuda-)
    + [more](#more)
    + [less](#less)
    + [top](#top)
    + [tail](#tail)
  * [Comandos de navegación por el sistema de ficheros](#comandos-de-navegaci-n-por-el-sistema-de-ficheros)
    + [ls (Listar)](#ls--listar-)
    + [cd (Cambiar Directorio)](#cd--cambiar-directorio-)
  * [Comandos de edición de ficheros y carpetas](#comandos-de-edici-n-de-ficheros-y-carpetas)
    + [mv (mover)](#mv--mover-)
    + [cp (copiar)](#cp--copiar-)
    + [rm (remover - borrar)](#rm--remover---borrar-)
    + [mkdir (crear directorio)](#mkdir--crear-directorio-)
    + [rmdir (borrar directorio)](#rmdir--borrar-directorio-)
    + [touch](#touch)
    + [ln (enlazar - link)](#ln--enlazar---link-)
  * [Comandos mostrar información](#comandos-mostrar-informaci-n)
    + [cat (concatenar)](#cat--concatenar-)
    + [tac (concatenar al revés)](#tac--concatenar-al-rev-s-)
    + [echo (eco)](#echo--eco-)
    + [stat (estadísticas)](#stat--estad-sticas-)
    + [diff (diferencia)](#diff--diferencia-)
  * [Comandos de búsqueda](#comandos-de-b-squeda)
    + [locate (localizar)](#locate--localizar-)
    + [find (Buscar)](#find--buscar-)
  * [Comandos relativos a aplicaciones](#comandos-relativos-a-aplicaciones)
    + [which](#which)
    + [whereis](#whereis)
    + [APT](#apt)
  * [Comandos relativos a permisos](#comandos-relativos-a-permisos)
    + [chmod](#chmod)
      - [Permisos octales](#permisos-octales)
  * [Comandos de rendimiento - gestión de procesos](#comandos-de-rendimiento---gesti-n-de-procesos)
    + [Top](#top)
    + [PS](#ps)
    + [kill (Matar)](#kill--matar-)
  * [Comandos utilidades](#comandos-utilidades)
    + [WC (Word Count)](#wc--word-count-)
  * [Comandos relativos a la gestión de usuarios](#comandos-relativos-a-la-gesti-n-de-usuarios)
    + [id](#id)
    + [whoaim](#whoaim)
    + [useradd](#useradd)
  * [Otros comandos](#otros-comandos)
    + [Volcado de datos de terminal](#volcado-de-datos-de-terminal)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Comandos terminal Linux (Bash)


## Cheatsheets


## Comandos de información

### Man (Manual)
Ejecuta el manual del comando proporcionado como argumento

```console
man top
```
Para salir pulsar **q**

Si se desea añadir man en diferentes lenguajes podemos consultar el procedimiento descrito en:
[https://askubuntu.com/questions/1113648/linux-man-pages-in-different-languages](https://askubuntu.com/questions/1113648/linux-man-pages-in-different-languages)

### Help (Ayuda)

La mayoría de los comandos tienen un argumento para mostrar su ayuda.
Para ello existe el argumento extendido **--help** y a veces su versión corta **-h**

```console
 cp --help
```

### more

### less

### top

### tail

## Comandos de navegación por el sistema de ficheros

### ls (Listar)
Lista los archivos y directorios contenidos en el directorio en el que se ejecuta el comando.

Argumentos habituales:
* **-l**: Muestra los resultados como un listado
* **-a**: Muestra todos los resultados incluyendo aquellos archivos y directorios ocultos

```console
 ls -la
```

### cd (Cambiar Directorio)

Cambia al directorio especificado

```console
 cd /directorio/subdirectorio/
```

**Casos especiales**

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

## Comandos de edición de ficheros y carpetas
### mv (mover)

### cp (copiar)

### rm (remover - borrar)

### mkdir (crear directorio)

### rmdir (borrar directorio)

### touch
Crea un fichero con el nombre proporcionado
```console
touch nombrefichero
```

Argumentos:

* -t: Modifica la fecha de creación a la fecha proporcionada

```console
 touch -t 202003041220:22
```
### ln (enlazar - link)
Crea enlaces (accesos directos)
Los enlaces pueden ser hard o soft. Si son hard crea una copia referenciada completa del fichero. Si son soft crea un enlace símbolico que apunta a la localización del fichero. Si el fichero referenciado cambia de localización el enlace se "rompe".

Ejemplo de creación de un enlace simbólico.
```console
 ln -s /etc/init.d acceso_a_init.d
```

[Diferencias entre soft y hard links](https://www.moreofless.co.uk/linux-difference-soft-symbolic-link-and-hard-link/)Diferencias entre soft y hard links

## Comandos mostrar información

### cat (concatenar)

### tac (concatenar al revés)

### echo (eco)
Muestra en terminal el objeto proporcionado, normalmente una variable.

```console
 echo $PS1
```

### stat (estadísticas)

### diff (diferencia)

## Comandos de búsqueda
### locate (localizar)

### find (Buscar)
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

### APT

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

### Top
```console
 find . -maxdepth 1 -type f -iname "fichero?" -exec rm {} \;
```

### PS

Muestra información de los procesos activos

```console
 ps -aux
```

### kill (Matar)
Conocido como matar el proceso, finaliza el proceso indicado

## Comandos utilidades

### WC (Word Count)

```console
 wc
```

## Comandos relativos a la gestión de usuarios

### id

### whoaim
Muestra el usuario con el que estamos conectados
```console
bjlanza@kali:~$ whoami
bjlanza
```

### useradd

## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```