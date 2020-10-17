In this part we will do following

0) First k8s commands
1) Deployment
2) Service
3) Case staticws
4) Deployment of multi pod app 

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

See: [https://kubernetes.io/docs/concepts/workloads/controllers/deployment/](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## Service

## Case staticws

## Azure vote application
[https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough)
