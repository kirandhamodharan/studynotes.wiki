**SYNTAX / COMMANDS OF DOCKERFILE**
==========================
FROM <base image>
COPY <src> <dest>
EXPOSE <port>
RUN <command> -- execute commands as if they're running from a command shell
CMD .. the default command to run when a container is launched. Eg:- CMD ["nginx", "-g", "daemon off;"]
ENTRYPOINT .. Alternative to CMD command.. ENTRYPOINT defines a command which can have arguments passed to it when the container launches.

**BUILD**
=============
docker build -t mytestimage:v1 .

SEARCH
=============
Search for a image in remote registry
docker search <name>

LIST IMAGES
=============
docker images

RUN
=============
docker run -d redis [-d Option::: Runs in background]
docker run -d -p 80:80 webserver-image:v1 [Binds port on the container to the Host]
docker run -d --name redisMapped -v /opt/docker/data/redis:/data redis [-v option::: maps path on Docker Host to the containers]
docker run -it ubuntu bash .....allows to get access to a bash shell inside of a container.
docker run  -e NODE_ENV=production .. allows you to set environment variable
```````
To create a static web server using nginx server
FROM nginx:alpine
COPY . /usr/share/nginx/html
```````

docker run -d --name redisMapped -v /opt/docker/data/redis:/data redis [-v option::: maps path on Docker Host to the containers]
Using docker run -it ubuntu bash allows to get access to a bash shell inside of a container.



docker logs <friendly-name|container-id>
provides more details about a running container, such as IP address.
docker inspect <friendly-name|container-id>
