This part will introduce volumes in Docker. 

## Create volume
Create a volume: 
```
docker volume create myvolume 
```
Check if volume is created with: 
```
docker volume ls 
```
You can inspect the volume with: 
```
docker volume inspect myvolume 
```
## Mount a volume
You can use this volume if you run a container with: 
```
docker container run -it -v myvolume:/tmp alpine 
```
Add a file to /tmp directory
```
cd tmp 
echo "this a testfile" > test.txt 
ls 
```
Open a new powershell and inspect the container 
```
docker container inspect <container-id> 
```
Search for a mount and you will see that the volume is mounted. 
Verify that you can’t delete your volume 
```
docker volume rm myvolume 
```
Note in the docker “volume inspect myvolume” there are no lines: “connected to a container”. 
Run a new container and mount the volume myvolume. 
```
docker container run -it -v myvolume:/tmp alpine 
```
Verify that you see the file you put in the volume and you can use it in the newly created container. 
```
cd tmp  
ls 
cat test.txt  
```
Stop de container with exit. 
Go back to your other powershell with interactive alpine container. 
Give exit. 

## Delete volume
Now you can delete your volume myvolume: 
```
docker volume rm myvolume  
```
Note that also stopped containers can have a mount to the volume. 

There is also the prune command: 
```
docker volume prune 
```
Note that Docker also uses volumes for the Docker processes. 

