1. install etcd
```
curl -L  https://github.com/coreos/etcd/releases/download/v2.1.0-rc.0/etcd-v2.1.0-rc.0-linux-amd64.tar.gz -o etcd-v2.1.0-rc.0-linux-amd64.tar.gz
tar xzvf etcd-v2.1.0-rc.0-linux-amd64.tar.gz
cd etcd-v2.1.0-rc.0-linux-amd64
./etcd
```
2. Usage etcd
```
etcdctl ls  /path   //view dir
etcdctl get  /pathkey  //view data
etcdctl mkdir /path       //create dir
etcdctl mk    /pathkey value   //set key value
etcdctl exec-watch --recursive  /example -- echo "hello"
```
3. Curl etcd
```

```