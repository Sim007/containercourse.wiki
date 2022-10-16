## Prerequisites
- Internet + browser
- Docker account

Goto
- URL: [https://labs.play-with-k8s.com/](https://labs.play-with-k8s.com/)
- Start new instance
- Give alt-enter for full screen
```
kubeadm init --apiserver-advertise-address $(hostname -i) --pod-network-cidr 10.5.0.0/16
```
This can take several minutes
```
kubectl apply -f https://raw.githubusercontent.com/cloudnativelabs/kube-router/master/daemonset/kubeadm-kuberouter.yaml
```
## Alternative
Doing k8s on interactive tutorial of kubernetes.io
```
https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-interactive/ 

Click to connect
Click start
Wait untill environment is ready
Make full screen (icon right above)
```


## My first k8s steps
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
### k8s cluster and namespace
Which cluster?
```
kubectl config current-context
```
If not the correct cluster
```
kubectl config get-contexts
kubectl config use-context <my-cluster-name>
```
Which namespaces?
```
kubectl get namespaces
```
Which namespace?
```
kubectl config view --minify | grep namespace:
```
Making use of view command
```
kubectl config view
```
If not correct namespace
```
kubectl get namespaces
kubectl config set-context --current --namespace=<namespace>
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

### A deployment
Deploy an example from a deployment yaml from github:
```
kubectl apply -f https://raw.githubusercontent.com/Sim007/staticws/master/Staticws.yaml
```
Check your deployment
```
kubectl describe deployment staticws
```
Check how many pods there are:
```
kubectl get pods
```
Note: in play-with-k8s the pods get status pending! - because the cluster is not configured correctly.  

With more information
```
kubectl get pods -o wide
```
With the labels
```
kubectl get pods --show-labels
```
Description of a pod
```
kubectl describe pod <podname>
```
### Delete a pod
Suppose you want to delete a pod. You know the command kubectl delete pod:
```
kubectl delete pod <podname>
```
Check the pods:
```
kubectl get pods
```
What do you see? perhaps over 1 minute?
Tip: to get the prompt back: give ctrl-C 

You can not delete a pod this way because you gave k8s a declarative deployment yaml. If want to change a number of pods you have to change the deployment yaml.

If you want delete all pods than you can delete the deployment!  
### Delete a deployment
Check the name of the deployment:
```
kubectl get deployments
```
```
kubectl delete deployment staticws-deployment
```
Check the pods:
```
kubectl get pods
```

Here you can find a cheatsheet
[https://kubernetes.io/docs/reference/kubectl/cheatsheet/](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
