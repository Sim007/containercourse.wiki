## Demo
Focus on
- ACR (Azure Container Registry)
- AKS (Azure Kubernetes Service)
- ACI (Azure Container Instatance)

## Portal or Azure CLI (laptop or Cloudshell)
[https://portal.azure.com/#home](https://portal.azure.com/#home)    
[https://shell.azure.com/](https://shell.azure.com/)
```
az --help
```


Create/Container
[https://portal.azure.com/#create/hub](https://portal.azure.com/#create/hub)  
Show input of:
- ACR
- AKS
- ACI

## ACI
I have a container image, Azure please run it.  
Input: place of container image.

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

## AKS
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
