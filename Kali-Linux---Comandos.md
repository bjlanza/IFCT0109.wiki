Conocer la dirección ip interna o externa.
```console
ip a s | grep -w inet | awk '{ print $2}'
```


##Tor
Sin tor
```console
wget -qO - https://api.ipify.org; echo
```
Con tor
```console
torshocks wget -qO - https://api.ipify.org; echo
```