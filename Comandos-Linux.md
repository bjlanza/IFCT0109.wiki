# Comandos terminal Linux (Bash)

## Comandos de información

### Man (Manual)
Ejecuta el manual del comando proporcionado como argumento

```console
man top
```
Para salir pulsar **q**

## Comandos de edición de ficheros y carpetas

### Touch
Crea un fichero con el nombre proporcionado

```console
touch nombrefichero
```

## Comandos de búsqueda


### Find
El comando Find busca los archivos y carpetas que concuerden con los parámetros de búsqueda, pudiendo realizar acciones sobre dichos comandos.

**Argumentos**
* **-iname**: Busca sin ser sensible a mayúsculas
* **-maxdepth**: Busca hasta el nivel de profundidad máximo definido (Ex: _-maxdepth 3_)
* **-type**: Busca ficheros o carpetas (Ex: _-type f)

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


## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```