# Comandos terminal Linux (Bash)

## Comandos de información

### Man (Manual)
Ejecuta el manual del comando proporcionado como argumento

```console
man top
```

## Comandos de edición de ficheros y carpetas

Touch
```console
touch nombrefichero
```

## Comandos de Búsqueda


### Find
El comando Find busca los archivos y carpetas que concuerden con los parámetros de búsqueda, pudiendo realizar acciones sobre dichos comandos.

**Argumentos**
* **-maxdepth**: Busca hasta el nivel de profundidad máximo definido (Ex: _-maxdepth 3_)

Borrar ficheros que se ajusten a un patrón de búsqueda
```console
 find . -maxdepth 1 -type f -iname "fichero?" -exec rm {} \;
```


### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```