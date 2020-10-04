## Environment

### Prerequisites
- Internet + browser
- Docker account

Goto
- URL: [abs.play-with-k8s.com/](abs.play-with-k8s.com/)
- Start new instance
```
kubeadm init --apiserver-advertise-address $(hostname -i) --pod-network-cidr 10.5.0.0/16
```
This can take several minutes
```
kubectl apply -f https://raw.githubusercontent.com/cloudnativelabs/kube-router/master/daemonset/kubeadm-kuberouter.yaml
```

## My first k8s steps
Which version
```
kubectl version
```
Getting help
```
kubectl help
```
Get more help 
``` 
kubectl get --help
```
How many nodes to we have and what version (1 node)
```
kubectl get nodes
```
```
kubectl describe nodes
```


