## Linux alpine container

Open a docker CLI. 

For showing the container basic operation we will use a small Linux container called alpine. We will run command ‘ls’ in the container. 
To run a container to execute "ls -l" command in the container, from a container image named alpine, give:  
```
docker container run alpine ls -l 
```
You will see the directory listing from the container. After the ls -l command is executed the container will stop. 

If you want to see all running containers you can list them: 
```
docker container ls 
```
You will not see the alpine container running, because it has done its job. With option -a you also see the stopped containers 
```
docker container ls -a 
```
You will see that the container gets an id and (generated) name. Please note that the id and name are unique in your DockerHost. You need the id or name to do a container operation. Note there is also an image name. 

You can start a stopped container with: 
```
docker container start <container name> OR <container-id> 
```
You can delete a stopped container with: 
```
docker container rm <container name> OR <container-id> -a
```
Here is an example with command ping 8.8.8.8. This container will run forever until you stop it. 
You can also name your alpine container: 
```
docker container run --name myalpine alpine ping 8.8.8.8 
```
You can list the properties of a specific container with: 
```
docker container ls -f name=myalpine 
```
You can format the output with –format. Example: 
```
docker container ls --format "table {{.ID}}\t {{.Names}}\t {{.Size}}\t {{.Image}}"  
```
You can also pipe the output with command 
```
docker container ls | findstr <string> 
```
 

You can log the output with: 
```
docker container logs myalpine 
```
You can inspect the container with 
```
docker container inspect myalpine 
```
You can stop the container with 
```
docker container stop myalpine 
```
You can delete a stopped container with: 
```
docker container rm myalpine 
```
You can delete a running container with -f option (force) 
```
docker container rm myalpine -f 
```
You can also delete all stopped containers with: 
```
docker container prune -f 
```
You can delete all running containers with (use with care): 
```
docker container rm -f $(docker container ls -aq) 
```
 