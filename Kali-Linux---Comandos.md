Conocer la dirección ip interna o externa.
```console
ip a s | grep -w inet | awk '{ print $2}'
```