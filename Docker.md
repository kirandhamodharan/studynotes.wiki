***
**Syntax / Commands of Dockerfile**
* ``FROM <base image>`` -- should be the first line of the Dockerfile 
* ``COPY <src> <dest>`` -- copy file to the container's image
* ``EXPOSE <port>``     -- tell Docker which ports should be open. multiple ports can specified. Eg: ``EXPOSE 80 433`` or ``EXPOSE 7000-8000``
* ``RUN <command>`` -- execute commands as if they're running from a command shell
* ``CMD`` -- the default command to run when a container is launched. If the command requires arguments then it's recommended to use an array. Eg:- ``CMD ["nginx", "-g", "daemon off;"]``
* ENTRYPOINT -- Alternative to CMD command. ``ENTRYPOINT`` defines a command which can have arguments passed to it when the container launches.

***
**BUILD**
* ``docker build -t mytestimage:v1 .``
***
**TAG**
* ``docker tag <umgname1><ver1> <umgname2><ver2>``
* 'tag' creates new reference of an existing image. [same as "-t" option for "docker build"]. The image Id will be same for the new tag name created
***
**SEARCH**
* Search for a image in remote registry ``docker search <name>``

***
**List Images**
* ``docker images``

***
**Run docker image**
* `docker run -d redis` [-d Option::: Runs in background]
* `docker run -d -p 80:80 webserver-image:v1` [Binds port on the container to the Host `-p <host port:container port>`]
* `docker run -d --name redisMapped -v /opt/docker/data/redis:/data redis` [-v option::: maps path on Docker Host to the containers]
* `docker run -it ubuntu bash` .....allows to get access to a bash shell inside of a container.   
`docker run -it webapp:v1 /bin/sh` [for alpine based images]
* `docker run -e NODE_ENV=production` .. allows you to set environment variable
```````
To create a static web server using nginx server
1. FROM nginx:alpine
2. COPY . /usr/share/nginx/html
```````
* `docker run -d --name redisMapped -v /opt/docker/data/redis:/data redis` [-v option::: maps path on Docker Host to the containers]
* `docker run -it ubuntu bash` allows to get access to a bash shell inside of a container.

***
**Container related**

* `docker logs <friendly-name|container-id>` -- provides more details about a running container, such as IP address.
* `docker inspect [OPTIONS] NAME|ID [NAME|ID...]`

