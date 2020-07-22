Conocer la dirección ip interna o externa.
```console
ip a s | grep -w inet | awk '{ print $2}'
```
  

## TOR 
Sin TOR  
```console
wget -qO - https://api.ipify.org; echo
```
Con TOR  
```console
torshocks wget -qO - https://api.ipify.org; echo
```

Activar TOR por defecto  

```console
#On / off
source torshocks on
```