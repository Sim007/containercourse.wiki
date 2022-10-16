In this part we will do following

1) First k8s commands
2) Deployment with nginx pod
3) Service with staticws
4) Deployment of multi pod app 
5) Demo on AKS (Azure)

## Prerequisites
- docker desktop
- visual code

Interactive env: https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-interactive/ 

## 1) First commands & demo declarative
Goto [https://github.com/Sim007/containercourse/wiki/160-My-first-k8s-commands](https://github.com/Sim007/containercourse/wiki/160-My-first-k8s-commands)

## 2) Deployment with nginx pod

We will use a nginx container.
We will get container image from the Docker Hub.
You can check this on Docker Hub: https://hub.docker.com/_/nginx
Click on tags to see the versions

Example deployment yaml:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21.0-alpine
        ports:
        - containerPort: 80
```

Copy of yaml: [https://github.com/Sim007/containercourse/blob/main/examples/nginx/nginx.yaml](https://github.com/Sim007/containercourse/blob/main/examples/nginx/nginx.yaml)

_Deploy version nginx 1.21.0-alpine_
```
kubectl apply -f https://raw.githubusercontent.com/Sim007/containercourse/main/examples/nginx/nginx.yaml
```
Check if the pods are running:
```
kubectl get pods
```
You want to check if you can access nginx pod.
We do this on CLI with curl command <IP> adress, directly to pod. 
As we have see this not handy, because pods come and go with new IP adresses.
We only do this to check if the pod is running.
```
# Find IP of the pod
kubectl get pod -o wide
# curl IP adress of pod
curl <IP>
# you will see html code of the homepage of nginx
```
Runnning pods, you can access the pod within:
```
kubectl get pods
kubectl exec -it <podname> -- sh
```
You are in the container and give linux commands and check nginx
```
ls
ls -la

cat /usr/share/nginx/html/index.html

```

# home directory of ngnix
cd 


  
Suppose you like to update to new version.  
_Deploy version nginx 1.22-alpine_
```
kubectl apply -f https://raw.githubusercontent.com/Sim007/containercourse/main/examples/nginx/nginx:1.22-alpine.yaml
```
Check if the pods are running:
```
kubectl get pods
```

Note:
The workflow is changing the file in git. For the demo / DIY it is easier to apply a new file with the same deployment object. In this case ngnix-deployment. 

See also : [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## 3) Deployment and Service with staticws

_Case staticws_
We have seen staticws sample and this part we will explore more about the k8s objects.
yaml: [https://raw.githubusercontent.com/Sim007/containercourse/main/examples/staticws/staticws.yaml](https://raw.githubusercontent.com/Sim007/containercourse/main/examples/staticws/staticws.yaml)

### Deployment + service in 1 yaml
_Deployment_  
1) labels
2) x pods --> replication set
3) pod 
_service_
1) type LB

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
You can open staticws with on k8s cluster on localhost:
```
localhost:<port>
```
You can see staticws is running with LB
```
curl <ClusterIP>
```

## 4) Multi application: Azure vote application

Start multi container application with the following yaml:
```
kubectl apply -f https://raw.githubusercontent.com/Sim007/containercourse/main/examples/voting-app/votingapp.yaml
```
You can see the running pods:
```
kubectl get pods -o wide
```
Show IP and port:
```
kubectl get svc -o wide
```
You can open the application with:
```
http://<IP>:<poort>
```
  
Example by:
[https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)  
Start with chapter Run application  

## 5) Demo on AKS
Managed kubernetes cluster  
Pay for IaaS: VM`s, network and storage

Show existing AKS:
- overview
  - connect (info om te connecten)
- kubernetes resources, dashboard, preview
- Nodepools, verschillende soorten VM´s, scale on VM´s en update k8s nodes
- Configurations, update k8s management
- Properties
- Infrastructure resource group from properties
