# TOC
- [Comandos terminal Linux (Bash)](#comandos-terminal-linux--bash-)
  * [Cheatsheets](#cheatsheets)
  * [Comandos de información](#comandos-de-informaci-n)
    + [Man (Manual)](#man--manual-)
    + [Help (Ayuda)](#help--ayuda-)
  * [Comandos de edición de ficheros y carpetas](#comandos-de-edici-n-de-ficheros-y-carpetas)
    + [ls (Listar)](#ls--listar-)
    + [cd (Cambiar Directorio)](#cd--cambiar-directorio-)
    + [mv (mover)](#mv--mover-)
    + [cp (copiar)](#cp--copiar-)
    + [rm (remover - borrar)](#rm--remover---borrar-)
    + [mkdir (crear directorio)](#mkdir--crear-directorio-)
    + [rmdir (borrar directorio)](#rmdir--borrar-directorio-)
    + [touch](#touch)
  * [Comandos mostrar información](#comandos-mostrar-informaci-n)
    + [cat](#cat)
    + [tac](#tac)
    + [echo](#echo)
    + [stat](#stat)
    + [diff](#diff)
  * [Comandos de búsqueda](#comandos-de-b-squeda)
    + [Find (Buscar)](#find--buscar-)
  * [Comandos de rendimiento - gestión de procesos](#comandos-de-rendimiento---gesti-n-de-procesos)
    + [Top](#top)
    + [PS](#ps)
  * [Comandos utilidades](#comandos-utilidades)
    + [WC (Word Count)](#wc--word-count-)
  * [Comandos relativos a la gestión de usuarios](#comandos-relativos-a-la-gesti-n-de-usuarios)
    + [id](#id)
    + [whoaim](#whoaim)
    + [useradd](#useradd)
  * [Otros comandos](#otros-comandos)
    + [Volcado de datos de terminal](#volcado-de-datos-de-terminal)


# Comandos terminal Linux (Bash)


## Cheatsheets


## Comandos de información

### Man (Manual)
Ejecuta el manual del comando proporcionado como argumento

```console
man top
```
Para salir pulsar **q**

### Help (Ayuda)

La mayoría de los comandos tienen un argumento para mostrar su ayuda.
Para ello existe el argumento extendido **--help** y a veces su versión corta **-h**

```console
 cp --help
```

## Comandos de edición de ficheros y carpetas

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

## Comandos mostrar información

### cat

### tac

### echo

### stat

### diff

## Comandos de búsqueda

### Find (Buscar)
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

## Comandos utilidades

### WC (Word Count)

```console
 wc
```

## Comandos relativos a la gestión de usuarios

### id

### whoaim

### useradd

## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```