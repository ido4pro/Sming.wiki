## Install docker

Visit the official [Docker Installation Page](https://docs.docker.com/engine/installation/) and follow the instructions tailored for your operating system. 
 
## Install docker-compose

Docker Compose makes dealing with the orchestration processes of Docker containers (such as starting up, shutting down, and setting up intra-container linking and volumes) really easy. 

With docker compose we can define the entire multi-container application in single file and then the application can be spinned up using one command.

Visit the official [Docker Compose Installation Page](https://docs.docker.com/compose/install/) and follow the instructions tailored for your operating system. 

## Ajust your setting

```
sming-ide:

 build: .
 
 volumes:
   - ../../Sming/:/opt/sming/
   
 ports:
 #choose a free port to connect to the web C9 editor
 - "10080:80"
 
 devices:
  # uncomment to map your serial USB adaptator 
  #- "/dev/ttyUSB0:/dev/ttyUSB0"

 
 privileged: true

```

## Start your container

```shell
cd /opt/sming/docker/ && docker-compose -f sming-ide.yml up -d

```
## Open your browser

http://localhost:10080

![https://github.com/SmingHub/Sming/wiki/images/c9-1.png](IDE)

[![ESP8266 Blink example](images/c9-1.png)](images/Blink.JPG)





