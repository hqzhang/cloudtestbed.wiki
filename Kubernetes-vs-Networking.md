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
selector: myapp
endpointer --
ReplicationController  --( controller-manager)
selector: myapp
pod--(docker) label: myapp
```