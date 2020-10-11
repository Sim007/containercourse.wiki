## Docker images

List docker images
```
docker image ls
```
shorthand: docker images

List docker images hello-world (Linux)
```
docker image ls | grep <name>
```
List docker images hello-world (Windows)
```
docker image ls | find <name>
```
Delete image by name
```
docker image rm <name>
```

## Docker containers
List docker running containers
```
docker docker container ls
```
shorthand: docker ps
List docker all containers
```
docker docker container ls -a
```
shorthand: docker ps -a

List docker container <name> (Linux)
```
docker container ls | grep <name>
```
List docker container <name> (Windows)
```
docker image ls | find <name>
```
Delete image by name
```
docker image rm <name>
```
## Delete more
```
docker image prune --all
```
```
docker container prune
```
```
docker system prune -f
```
