## Tabla de Contenidos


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

Volver al directorio anterior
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
Concatenar. El comando cat concatena archivos y los muestra en el salida estándar.

Sintaxis\n

cat [OPCIONES] [ARCHIVO]...

```console
 cat fichero
```

Opciones
* **-A:** Mostrar todo.
* **-b:** Omitir los números de línea para los espacios en blanco en el salida.
* **-e:** Un carácter $ se mostrará al final de cada línea anterior a una nueva línea.
* **-E:** Muestra un $ (símbolo del dólar) al final de cada línea.
* **-n:** Numera todas las líneas en el salida.
* **-s:** Si el salida tiene múltiples líneas vacías las sustituye con una única línea vacía.
* **-T:** Muestra los caracteres de tabulación en el salida.
* **-v:** Los caracteres no mostrados (con la excepción de tabuladores, nuevas líneas y saltos de página) se muestran. 

Crear un fichero nuevo o sobreescribir un fichero existente.
```console
 cat>fichero1.txt
```

Añadir contenido a un fichero
```console
 cat>>fichero1.txt
```
Para concatenar varios ficheros
```console
 cat>>fichero1.txt fichero2.txt
```
Concatenar 2 ficheros y mostrarlos mediante less
```console
 cat>>fichero1.txt fichero2.txt | less
```

Concatenar 2 ficheros y mostrarlos mediante less
```console
 cat fichero1.txt fichero2.txt | less
```

Concatenar 2 ficheros y añadirlos a un tercero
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

Para saber el id de un proceso realiza un ps -aux
```console
 ps -aux
```

## Comandos utilidades

### wc

```console
 wc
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

### netstat
Muestra un informe detallado de las conexiones establecidas por la máquina. Especificando puerto y servicio.

```console
 netstat
```
![netstat_info](https://user-images.githubusercontent.com/4384524/76323375-ec9d0380-62e4-11ea-9557-8803f6d524e5.png)

### wget

```console
 wget http://www.direccionweb.com
```

### curl

```console
 curl http://www.direccionweb.com
```

## Editores de texto
### Gedit

### Nano

Nano es un editor de texto incorporado en las mayorías de las distribuciones de Linux.
Si el fichero que se indica no existe, nano lo crea.

```console
 nano fichero
```
![info_nano](https://user-images.githubusercontent.com/4384524/76323544-24a44680-62e5-11ea-9252-ace5b5483554.png)

Para salir presionar control + X.

### Vim


## Comandos criptografía

### md5sum
Muestra el hash md5 de un fichero. 

```console
 md5sum fichero
```
![info_md5](https://user-images.githubusercontent.com/4384524/76325159-4dc5d680-62e7-11ea-9ee8-2f4273978983.png)

### sha256sum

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

## Otros comandos

### Volcado de datos de terminal
Realiza un volcado del trafico tcp
```console
tcpdump -nli eth "port 443"
```