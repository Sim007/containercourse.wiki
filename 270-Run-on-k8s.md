In this part we will do following

0) First k8s commands
1) Deployment
2) Service
3) Case staticws
4) Deployment of multi pod app 
5) Demo on AKS (Azure)

## Prerequisites
- docker desktop
- visual code

## First commands & demo declarative
Goto [https://github.com/Sim007/containercourse/wiki/160-My-first-k8s-commands](https://github.com/Sim007/containercourse/wiki/160-My-first-k8s-commands)

## Deployment

Example deployment yaml:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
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
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

Copy of yaml: [https://github.com/Sim007/containercourse/blob/main/examples/nginx/nginx.yaml](https://github.com/Sim007/containercourse/blob/main/examples/nginx/nginx.yaml)
  
See: [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## Service

## Case staticws
We have seen staticws sample and this part we will explore more about the k8s objects.
yaml: [https://raw.githubusercontent.com/Sim007/containercourse/main/examples/staticws/staticws.yaml](https://raw.githubusercontent.com/Sim007/containercourse/main/examples/staticws/staticws.yaml)

### Deployment + service in one yaml
_Deployment_  
1) labels
2) # pods --> replication set
3) pod 
_service_
type LB


## Azure vote application
[https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)


## Demo on AKS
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
