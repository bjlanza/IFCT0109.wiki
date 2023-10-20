# Taller Docker

## Instalar Docker  

[Tutorial Docker](https://www.digitalocean.com/community/tutorials/como-instalar-y-usar-docker-en-ubuntu-18-04-1-es)

[https://hackpuntes.com/instalacion-de-docker-en-kali-linux/](https://hackpuntes.com/instalacion-de-docker-en-kali-linux/)

[https://linuxhint.com/install_docker_kali_linux/](https://linuxhint.com/install_docker_kali_linux/)  

```console  
echo 'deb [arch=amd64] https://download.docker.com/linux/debian buster stable' | sudo tee /etc/apt/sources.list.d/docker.list
```

Otro  
```console  
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
```

## Portainer  

```console  
docker volume create portainer_data
docker run -d -p 8000:8000 -p 9000:9000 -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer
```

## Webgoat con docker  

```console  
docker run -p 8080:8080 -p 9090:9090 -e TZ=Europe/Madrid webgoat/goatandwolf
```

## Red Blockchain  

[https://github.com/blockchainempresarial/curso-hyperledger-fabric.git  ](https://github.com/blockchainempresarial/curso-hyperledger-fabric.git  )
