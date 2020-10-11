The examples are given to showcase how easy it is to start a docker container from public container images.  


## Example asp app

```
docker run --rm -it -p 8000:80 mcr.microsoft.com/dotnet/core/samples:aspnetapp
```
More info: [https://github.com/dotnet/dotnet-docker/tree/master/samples/aspnetapp](https://github.com/dotnet/dotnet-docker/tree/master/samples/aspnetapp)
  
### Private container
```
docker run -it --rm -p 8000:80 --name myaspsite sim007/aspnetappdemo 
```

## Portainer (Docker UI)
Portainer-ce is open source UI for Docker.   
Start a container with:
```
docker run -d -p 9000:9000 --name=portainer -v /var/run/docker.sock:/var/run/docker.sock portainer/portainer-ce
```
Open in browser with [http://localhost:9000](http://localhost:9000)  
Provide a password for the container, click create user and select local.  
Now you can browse around.   

An more advanced start Docker command can be:
```
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```

## PostgreSQL
In this example is showing how get PostgreSQL data based on alpine.  

Start the container with:
```
docker container run -d --name my-postgres -e POSTGRES_PASSWORD=secret01 postgres:alpine
```
You in the PostgreSQL container
```
docker container exec -it  my-postgres sh
```
Connect to your database with psql
```
psql -h localhost -U postgres
```
Now you can perform psql commands and SQL queries to the database server
```
help

\l

```
With \q you can leave psql.  
And with exit you can exit the container.

### pgadmin (WIP)
```
docker container run -p 9082:80 -e 'PGADMIN_DEFAULT_EMAIL=user@domain.local' -e'PGADMIN_DEFAULT_PASSWORD=SuperSecret' --name dev-pgadmin  dpage/pgadmin4
```
We have to connect to PostGreSQL server. To know the IP adress you can use:
```
docker inspect dev-postgres -f "{{json .NetworkSettings.Networks }}"
```
The IP you can use to connect.  

## Docker 101 course in a container
This is 101 course in a container  
Note: port 9080 is chosen by example. In documentation the server port is 80.  
Start container with:
```
docker run -d -p 9080:80 docker/getting-started
```
Open site with: [http://localhost:9080](http://localhost:9080)  
See github: [https://github.com/docker/getting-started](https://github.com/docker/getting-started)

## Linux distribution base container images
If you want to have several. You can use.

### Alpine
https://hub.docker.com/_/alpine  
```
docker container run -it alpine
```

### Debian
https://hub.docker.com/_/debian 
```
docker container run -it debian bash
```

### Ubuntu
https://hub.docker.com/_/ubuntu
```
docker container run -it ubuntu bash
```

### Ubuntu
https://hub.docker.com/_/centos
```
docker container run -it centos bash
```