## Linux alpine container

Open a docker CLI. 

For showing the container basic operation we will use a small Linux container called alpine. We will run command ‘ls’ in the container. To run a container to execute ls command in the container from a container image named alpine, give:  
```
docker container run alpine ls -l 
```
You will see the directory listing from the container. After the ls command is executed the container will stop. 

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
docker container rm <container name> OR <container-id> 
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
 

## With ASPNET container 

In this part you will learn, besides working with containers, that you can run many containers on one DockerHost. We will use an aspnet container as example. 

In the container we have a webserver and an aspnet website. 

We like to start the website in a browser. Default a container is not connected to the outside world. So we have to link to an available port on DockerHost. 

We can run the container with: 
```
docker run -it --rm -p 8000:80 --name myaspsite sim007/aspnetappdemo 
```
In a browser you can see the website with http://localhost:8000. 

We added the following in the command docker run: 

-it  interactive so you stop the website in the command line; 

--rm After you stop the container it will be deleted; 

-p   You have to explicitly open a port to access the container. In this case the app in the container listens on port 80. On the server we will open 8000 for this. So port 80 from the container links to port 8000 on the DockerHost (localhost:8000) 

Stop the website with ctrl-c and you will not find the container (running or stopped) with the docker container ls command. 

As said we can start several containers on the same Docker Host. 

 

Start in a new CLI: 
```
docker run -it --rm -p 8001:80 --name myaspsite1 sim007/aspnetappdemo 
```
Now you have two sites without changing any code and configuration. You can reach the sites with localhost:8000 and localhost:8001. 

So it is easy to run for example .Net Core 2.2 and .Net Core 3.0 on the same Dockerhost. 

 

Open a new Docker CLI. 

You can also stop the container with Docker CLI. 

Do not use –rm, so the container is not deleted and you can start it again. 

We can also use -d (detached) – so we still have our CLI  
```
docker run -d -p 8002:80 --name myaspsite2 sim007/aspnetappdemo 
```
Do the following: 

Stop the container – check if the site is available 

List stopped containers 

Start the site – see the site 
```
docker container stop myaspsite2 
```
```
docker container ls -a -f name=myaspsite2 
```
docker container start myaspsite2 
```
```
docker container ls -a -f name=myaspsite2 
```
We can go into the running container with: 
```
docker exec -it myaspsite2 sh 
```
Now you are in the container and can give Linux commands. 

Note: in the container world it is not best practice to change things in the container. You have to ask / make a new image. 
You exit the container (i.e. the shell) with ‘exit’. 

 

Stop the container and delete the container 
```
docker container stop myaspsite2 
```