# Dockerfile and multistage build 

In this part the following DIY parts:   

1) Dockerize staticws (as shown in demo)   

2) Dockerize aspnet Dockerize staticws

Bonus: Dockerize an Angular 8 app (https://github.com/Sim007/vbangularindocker) 

- Development 

- Production 

## Build Staticws 

Dockerfile is a text file which Docker uses to make a container image. Each line is a layer in the container image. Keep in mind that a layer is only stored once. You can see the file as a receipt or blueprint. Default it is named Dockerfile. 

A Dockerfile for a static website can be: 
```

FROM nginx:stable-alpine 

COPY index.html *.png /usr/share/nginx/html/ 
```

With the FROM command we install a webserver named nginx above alpine. We call such image a base image. The base image is used to put your application on top. In this case the base image is build and maintained by nginx inc (official image). 

Gitrepo: [https://ghithub.com/nginxinc/docker-nginx](https://ghithub.com/nginxinc/docker-nginx)  

DockerHub: [https://hub.docker.com/_/nginx/](https://hub.docker.com/_/nginx/)  


The next command is the copy command: copy the static files to the correct directory for nginx. 

Best practice is to have the Dockerfile in your source directory. So the copy command is reproducible. 

It is also possible to start with nothing, so-called scratch. You have to build it all by yourself. 

 

To build an image from a Dockerfile give the command docker image build: 
```
docker image build -t <repo>/<name>:tag . 
```
 

You give a name to your container image with -t option. Don’t forget the dot at the end (.)! It is used to specify the build directory. 

You can also use another name for the Dockerfile. You can specify this by starting with -f. 

Goto directory staticws or clone the repo https://github.com/Sim007/staticws  

 

Build the container with your own Dockerfile named myDockerfile. 
```
FROM nginx:stable-alpine 

COPY index.html *.png /usr/share/nginx/html/ 
```

Build it with 
```

docker image build -f myDockerfile -t <repo>/staticws:<tag> . 
```

See the output. How many layers are there? 

You can also check this with: 
```
docker image inspect <repo>/staticws:<tag> 
```

Change some static content and build it again. You can use the same image name. 

Add yourself as a maintainer in the MyDockerfile and build it again. 

Run the a container with: 
```

docker container run --name staticws -d -p <port>:80 <repo>/staticws:<tag> 
```

Open browser and browse to  

[http://localhost:<port> ](http://localhost:<port> ) 

 

## Multistage: dotnet example 

In this part we will use an aspnet website as example. Please note we are not learning dotnet. 

Clone the repo [https://github.com/dotnet/dotnet-docker.git](https://github.com/dotnet/dotnet-docker.git)  

Goto directory: <your path>\dotnet-docker\samples\aspnetapp 

We build the app based on Linux. In the directory is Dockerfile.alpine.x64. This the Dockerfile we presented in the presentation. 
```

docker image build -f Dockerfile.alpine-x64 -t aspnetapp . 
```
This will take a while because the image is rather big. Or perhaps you have to do this @home. 

You can run the app with: 

docker run --rm -it -p 8040:80 aspnetapp 

You can see the app with:  

localhost:8040 

Try something more challenging? Use your own source and run your own aspnet site with above Docker commands. 

It will run much faster because the base images are already on your machine! 

 

Angular Application 

In this part we will dockerize an Angular app. 

1) For development 

2) For production with multistage 

 

Goals of this part are: 

- How to build a DockerFile 

- How to build a container image 

- How to run a container 

We will use an example app of Angular 8 to show this. 

See readme.md from https://github.com/Sim007/vbangularindocker.git 