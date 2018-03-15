# Kubernetes Component:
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

# Kubernetes Layers
service --(kube-proxy) label: myapp
endpointer --
pod--(docker) label: myapp
