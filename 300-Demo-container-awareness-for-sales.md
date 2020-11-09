# Demo
- Docker Desktop
- Visual Code
- My first docker command + simple Docker staticws workflow
- Docker Hub
- My first k8s commands + run staticws


## Docker Desktop (W10 - Hyper-V version)

There is a whale icoon on the task bar

### Options 

### Settings
_settings_  
- resources
    - file sharing (share on disk)
- Docker engine
- Command line
- k8s (enable - reset) - if not enable - can you enable it
Lights for running Docker and k8s

### Switch to windows containers - show!
Docker Desktop can also use Windows containers instead of Linux containers

### Dashboard
_Containers/App_  
CLI (in de container) | stop | restart | delete  
_Images_
- inspect | pull | push | remove  
- run
- remote repository 

## Visual Code
We will use terminal plane for the Docker and k8s CLI (Ctrl-~ + powershell)

_Bonus_
In VS Code there are extensions for lot a things.  
Usefull extensions:
- Docker (Microsoft)
- Kubernetes (Microsoft)


## My first Docker commands

## Docker working?

Which version?
```
docker version
```
Check if the docker engine client and docker engine server are running

## Can we run containers?
```
docker container run hello-world
```
You will get output telling that Docker is working well.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.


## Need help?

Which Docker commands are there?
```
docker --help
```

Which parameters can we give for a docker command
```
docker container run --help
```
  
## Simple Docker workflow on Docker
A simple workflow is build-(share)-run

### Sources for staticws
The needed sources are on github.

Clone staticws repo or download a zip file
```
git clone https://github.com/Sim007/staticws.git
```
Goto the source directory
```
cd staticws/
```
### build the container image
```
docker image build -t mystaticws .
```
### run container
```
docker container run --name mystaticws -d -p4200:80 mystaticws
```
```
localhost:4200
```
It is very easy to run another container, try:

```
docker container run --name mystaticws1 -d -p4201:80 mystaticws
```
```
localhost:4201
```  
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
  
## My first k8s steps + run staticws
Which version?
```
kubectl version
```
### Getting help
```
kubectl help
```
Get more help 
``` 
kubectl get --help
```
### k8s nodes
How many nodes to we have and what version (1 node)
```
kubectl get nodes
```
Description of the nodes
```
kubectl describe nodes
```
### Deployment + service
You can deploy the app + service with:
```
kubectl apply -f https://raw.githubusercontent.com/Sim007/containercourse/main/examples/staticws/staticws.yaml
```
Check if pods are running:
```
kubectl get pods
```
You will see that there 10 pods are running.
You also have service loadbalancer. This object will direct your request to a pod.
```
kubectl get service -o wide
```
You will see on which port you can open staticws 
You can open staticws with:
```
localhost:<port>
```

