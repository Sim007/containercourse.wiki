In this part we learn what a registry is and which commands there are. 

## Docker hub
Open Docker hub on [https://hub.docker.com/](https://hub.docker.com/)

Login and browse around:
- your account
- your organisation

There is free plan with some conditions.
You can check your subscription on [https://hub.docker.com/billing/plan](https://hub.docker.com/billing/plan)

You can reach the hello-world image on the DockerHub on internet with: 
[https://hub.docker.com/_/hello-world/](https://hub.docker.com/_/hello-world/)  

You will see: 
- Version per OS 
- Tag 

We have also used the following official image: 
[https://hub.docker.com/_/alpine/ ](https://hub.docker.com/_/alpine/ )

For official images the security scanning per tag is on. 
See [https://hub.docker.com/r/library/alpine/tags/ ](https://hub.docker.com/r/library/alpine/tags/ ) 


## Container Registry in the Docker CLI
In Docker CLI you can list your container images on the DockerHub with: 
```
docker search <your docker-id> 
```
Docker will default search in the DockerHub for images. 

## Pull, tag and Push
You can pull a hello-world docker image: 
```
docker pull hello-world 
```
If you don’t provide a tag then you will get the latest tag. 
Note: the “tag latest” has no sematic value! It’s just a tag-name! 

If the image is already on your DockerHost it will not download again. 
Every container image has a unique digest. In fact each image layer has a unique digest.  

You can delete an image from your DockerHost with: 
```
docker image rm hello-world 
```
You will see it deletes layers. 

You can pull images without login. 
If you want to push containers you have to log in. You can do that with: 
```
docker login 
```
Enter docker-id and password. 

You can add the URL of your own registry to login. 
You have to tag your image before you can push it to your repo in the registry. 

Tag and push the hello-world image to your repo with: 
```
docker pull hello-world 
```
```
docker tag <repo>/hello-world <repo>/hello-world:latest 
```
```
docker push <repo>/hello-world:latest 
````
Go to the Docker Hub and check if your image is there. You have now tagged your image as a ‘latest version’. 

You can also check with: 
```
docker search <repo: your Docker-id> 
```
e.g. docker search centricms for repo with name centricms. 

Note: if you don’t give a <registry name> the default is the DockerHost (docker.io). 

## ACR
Sometimes you want your own private registry.  
Private container images on Docker hub is not sufficient
  
Show existing ACR
- overview
- quick start
- repository
- access keys
  
Note: with Azure AZR CLI you can also start a build process!
```
az acr build --help
```

### Bonus
You can also save your image on W10 filesystem with: 
```
docker save -o hello-world.tar hello-world 
```
where <image.tar> is the name of the tar-file you create (e.g. mycontainer.tar) and <image> is the name of your image (e.g. microsoft/aspnetcore). 

You can load it with (make sure your current directory contains hello-world.tar): 
```
docker load -i hello-world.tar 
```