# Kubernetes Component:
```
at master:
etcd;
kube-apiserver
kube-scheduler
kube-controller-manager
cloud-controller-manager
at node:
docker
kube-proxy
kubelet
addon:
DNS
WebUI
monitoring
logging.
```
# Kubernetes Layers
```
service --(kube-proxy) label: myapp
endpointer --
ReplicationController:selector: myapp; label: mayapp--( controller-manager)
deployment label: myapp; selector myapp
pod--(docker) label: myapp
```