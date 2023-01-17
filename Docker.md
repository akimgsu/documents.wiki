## Install
### VM ware(Hypervisor)
* Virtual box
### Network
* NAT nextwork: environment -> network -> Port forwarding
* sudo vim /etc/hostname
* sudo vim /etc/hosts
* sudo passwd woo : change password
* su - root
### Docker
* apt-get update & apt-get install -y openssh-server curl vim tree
* Repository - [docker](https://docs.docker.com/engine/install/ubuntu/)
* sudo docker version

## Container overview
* Docker Host(Linux Kernel)
* Docker Daemon: systemctl start docker
* Docker Client Command: docker
* hub.docker.com
* Container Image(s)
* Containerize (Running process)

### Dockerfile
* Docker can build images automatically by reading the instructions from a dockerfile
* top-down interpreter, Instruction(FROM COPY CMD ...)
* ref: https://kapeli.com/cheat_sheets/Dockerfile.docset/Contents/Resources/Documents/index
<img width="1189" alt="Screen Shot 2022-12-14 at 11 08 06 AM" src="https://user-images.githubusercontent.com/46454047/207647302-a802049b-0c1f-408d-b0dc-ae67dcdbf687.png">

### Deploy
* docker build -t [name:version] [path]
* docker run -d -p 80:80 --name web [container image]
* docker login
* docker push hellojs:latest

### Docker Registry
* Docker hub: hub.docker.com
* Private Registry

## Container Life Cycle
### image
* docker search [] images | docker search --help
* docker pull
* docker images --no-trunc
* docker inspect --format '{{.NetworkSettings.IPAddress}}' image
* docker rmi
### container
* docker create --name web nginx
* docker start web
* docker run --name web -d nginx (pull $ create & start)
* docker ps / stop / rm ....
### container manage
* docker rm $(docker ps --filter status=exited -q)
* docker top web
* docker logs -f web
* docker exec -it webn /bin/bash
* docker attach [] web

## Container Resource Management
### Memory
* docker run -d -m 512m nginx
* docker run -d -m 1g --memory-reservation 500m nginx
* docker run -d -m 200m --memory-swap 300m nginx
### CPU
* docker run -d --cpus=".5" ubuntu
* docker run -d --cpu-shares 2048 ubuntu | default is 1024
### Block I/O
* docker run -it --rm --blkio-seight 1000 ubuntu /bin/bash | default 500
* docker urn -it --rm device-write-iops /dev/vda:10 ubuntu /bin/bash

## Container Storage
### Volume
* Container image is readonly: Union File System(Overlay) 
* docker run -d --name db -v /dbdata:/var/lib/mysql -e PASS=password mysql
* docker run -d -v /webdata:/var/www/html:ro httpd (readonly)
### mysql volume mount example
* docker run -d --name db -v /dbdata:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=pass mysql
* docker exec -it db /bin/bash : connect db container with interactive terminal
* mysql -u root -p[password] : Create DB
* docker rm -f
* docker run -d --name db -v /var/lib/mysql -e MYSQL_ROOT_PASSWORD=pass mysql : docker volume: /var/lib/docker/volume/UUID/_data
* docker volume [ls/rm/...]
### web contents read-only volume mount example
* docker run -d -v /webdata:/var/share/nginx/html:ro -p 80:80 nginx
### Share data between containers
* create shell & dockerfile
```
FROM ubuntu:18.04
ADD df.sh /bin/df.sh
RUN chmod +x /bin/df.sh
ENTRYPOINT ["/bin/df.sh"]

#!/bin/bash
mkdir -p /webdata
while true
do
	df -h / > /webdata/index.html
	sleep 10
done
```
* docker build -t df [path dockerfile]
* docker run -v /webdata:/webdata -d --name disk df
* docker run -d -v /webdata:/var/share/nginx/html:ro -p 80:80 nginx

## Network
### Container Network Model
* virtual ethernet bridge : 172.17.0.0/16
* Based on L2
* veth(Tirtual Ethernet Device) interface
* docker0: check ip address -> host ethernet interface: [eth0/ eno0s3...] --> docker0
```
ip addr
brctl show
docker urn --name c1 -it busybox
docker inspect c1
docker run --name c2 -it byshbox
docker inspect c2
iptables -t nat -L -v
```
### Port forwarding
* iptables rull -p [hostPort:containerPort], -p containerPort, -P[from dockerfile expose]
* docker run --name web -d -p 80:80 nginx
* iptables -t nat -L -n -v
### user-defined bridge network
* docker network create --driver bridge --subnet 192.168.100.0/24 --gateway 192.168.100.254 mynet
* docker network ls
* docker run -d --name web -p 80:80 nginx
* curl localhost
* docker run -d --name appjs --net mynet --ip 192.168.100.100 -p 8080:8080 [image]
* curl localhost:8080
```
docker network create --driver bridge --subnet 192.168.100.0/24 mynet
docker network ls
docker run -it --name c1 --net mynet --ip 192.168.100.100 busybox
```
### Network between containers
* docker run -d --name mysql -v /dbdata:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=wordpress -e MYSQL_PASSWORD=wordpress mysql
* docker run -d --name wordpress --link mysql:mysql -e WORDPRESS_DB_PASSWORD=wordpress -p 80:80 wordpress

## Docker Compose
* create a docker-compose.yml 
* docker-compose up -d 










