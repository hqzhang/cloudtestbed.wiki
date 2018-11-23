#How to setup NFS 
Server side:
```
1)sudo apt install nfs-kernel-server
2)configure file:
echo "/ubuntu  *(ro,sync,no_root_squash)" >> /etc/exports
echo "/home    *(rw,sync,no_root_squash)" >> /etc/exports
(use * anyhost or use 192.168.56.102 )
3)echo "Hello world" >/ubuntu/testfile
4)sudo systemctl start nfs-kernel-server.service
```
Client side:
```
1) sudo apt install nfs-common
2) sudo mount -t nfs 192.168.56.101:/ubuntu /local/ubuntu
or echo "192.168.56.102:/ubuntu /local/ubuntu nfs rsize=8192,wsize=8192,timeo=14,intr" >>/etc/fstab
3) cat /local/ubuntu/testfile
hello world
```