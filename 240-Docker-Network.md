This workshop part we will introduce you to docker networking. 
You will create and connect and delete a docker network. 

## List and inspect docker network
You can list the networks: 
```
docker network ls 
```
You will see some default networks Docker Desktop creates. 

Inspect the default network: 
```
docker network inspect bridge 
```
If there are containers you will see in the output of inspect under "Containers" the connected containers in this network 
If you do docker run without a network, your container will be attached on the default bridge network. 

Run the following container: 
```
docker container run -d --name testcontainer <repo>/staticws 
```
Verify the container is connected to the bridge network: 
```
docker network inspect bridge  
```
or 
```
docker network inspect --format="{{range .Containers}} {{.Name}}{{end}}" bridge 
```

## Make new Docker network
Let’s make a new bridge (docker) network: 
```
docker network create -d bridge <your networkname> 
```
With ls you can see your new network: 
```
docker network ls 
```
You can see the details: 
```
docker network inspect <your networkname> 
```
You see the details of your bridge network. 

You also see that there are no containers in this network. 

Note: only running container are shown in docker inspect. 


## Connect container
You can run an alpine container and connect the container to your network with: 
```
docker container run -d --name myalpine1 --network <your networkname> alpine ping 8.8.8.8  
```
Verify that the container is connected: 
```
docker container inspect myalpine1  
```
Verify from the network that the container is connected: 
```
docker network inspect <your networkname> 
```

You can also pipe the output with Windows commands. Example: 
```
docker network inspect <your networkname> | findstr “myalpine1” 
```
If you don’t give a network in the docker container run command. It will be connected to the default network bridge. This network is started by Docker engine. 

In this case we started the container myalpine1 with a network. 
We can connect the myalpine1 to the default network with: 
```
docker network connect bridge myalpine1 
```
Verify that your container is connected: 
```
docker network inspect bridge 
```
You can also verify this from your container 
```
docker container inspect myalpine1  
```
The container is connected to 2 networks (bridge and <your networkname>) 
 
## Delete a Docker network
Try to delete your bridge network 
```
docker network rm <your networkname> 
```
Docker is preventing this. 

Stop and delete your alpine container and then delete your network. 
```
docker container stop myalpine1 
```
```
docker container rm myalpine1 
```
```
docker network rm <your network>
```