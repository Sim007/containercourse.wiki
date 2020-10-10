## Example asp app

```
docker run -it --rm -p 8000:80 --name myaspsite sim007/aspnetappdemo 
```
Open with: 

## Portainer


## PostgreSQL (Docker UI)
Start container with:
```
docker run -d -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```
Open in browser with [http://localhost:9000](http://localhost:9000)


## Docker 101 course in a container
This is 101 course in a container  
Note: port 9080 is chosen by example. In documentation the server port is 80.  
Start container with:
```
docker run -d -p 9080:80 docker/getting-started
```
Open site with: [http://localhost:9080](http://localhost:9080)
See github: [https://github.com/docker/getting-started](https://github.com/docker/getting-started)

