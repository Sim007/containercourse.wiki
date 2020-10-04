## Environment

### Prerequisites
- Internet + browser
- Docker account

Goto
- URL: [abs.play-with-k8s.com/](abs.play-with-k8s.com/)
- Start new instance
```
kubeadm init --apiserver-advertise-address $(hostname -i) --pod-network-cidr 10.5.0.0/16
kubectl apply -f https://raw.githubusercontent.com/cloudnativelabs/kube-router/master/daemonset/kubeadm-kuberouter.yaml
```

## 

kubectl