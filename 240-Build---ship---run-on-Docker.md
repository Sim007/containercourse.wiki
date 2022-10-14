## Build-Ship-Run with staticws with Docker Desktop

In this part we will do the following: 

1) clone repo 
2) change code in html 
3) build a staticws container image 
4) run the container and test the website, 
5) ship the container image to your repo on DockerHub
6) run the container with container image name of DockerHub
7) run your colleague’s container staticws 
   run on k8s - another workshop

8) Maintenance

## Clone git repo
If not already done
Clone git repo: https://github.com/Sim007/staticws 
```
git clone https://github.com/Sim007/staticws 
```

## Build 
Go to directory. 
Make some changes:  
1) add an image (png) in the directory
2) adjust some text and add png in the index.html 

Build the image with the provided Dockerfile 
```
docker image build -t mystaticws . 
```
## Run the container & test the container
Run a container with: 
```
docker container run -d -p 4200:80 mystaticws 
```
Goto website: 
http://localhost:4200 

Is your container result. Is it ok?  

## Share 
Tag the container image with repo name and the tag (version) v1.0.0.0 
```
docker tag mystaticws <repo>/mystaticws:v1.0.0 
```
Note this just a tag and no new container image
Push the image to your repo on DockerHub 
```
docker push <repo>/mystaticws:v1.0.0 
```

## Run with DockerHub container image name
```
docker container run -d -p 4200:80 <repo>/mystaticws:v1.0.0 
```
Note that:
- No Pull
- Same container image

## Run on play-with-docker 
Run the same container in play-with-Docker (https://labs.play-with-docker.com) 
Login with your Docker user and start a new VM and then start the container:
``` 
docker container run -d -p 4200:80 <repo>/mystaticws:v1.0.0
```
There is a button to show the website

## Run a staticws container of your colleague 
Ask the repo name of your colleague. 
Check the repo of your colleague on the Docker Hub. For example: 
https://hub.docker.com/r/sim007/staticws 

Run with: 
```
docker container run -d -p <port>:80 --name mystaticws <repo>/mystaticws:<tag> 
```
Remember that a port on your DockerHost is unique! 
Check the website with: 
http://localhost:<port> 

Make another change 

Make another change and follow the above steps to bake a new version of the container image. Decide if you want to use a new version tag. 
Difficult? Repetitive? Automate it! This is a kind of manual CI/CD pipeline. 

## Maintenance - go in the container
Sometimes you want to go in the container
You can do this with:
```
docker exec -it mystaticws sh
```
You get a linux prompt  
With exit you can exit from the container

## Bonus another way 
Another way to change (html page) 
You can change the static html on your laptop and copy the file into the container.  
It‘s not a recommended way of working but it is good to understand that there are files in the container and files on your W10 system. 
Open VS Code in the directory with the sources of staticws.  

Open a PowerShell window and run the container with the static website: 
```
docker container run --name staticws -d -p 4202:80 <repo>/mystaticws
```
Edit the index.html on your laptop and make a change and copy this in the container with: 
```
docker container cp index.html staticws:/usr/share/nginx/html/ 
```

Note it’s a look-alike with a line in the Dockerfile: 
COPY index.html *.png /usr/share/nginx/html/ 
