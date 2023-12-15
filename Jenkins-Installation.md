# Install Jenkins
## Install Procedure
```
Step 0: Install Centos7 on VirtualBox
settings: network NAT and hostonly
vim /etc/sysconfig/network-scripts/ifcfg-eth0 
change onboot=yes
systemctl restart network
Install wget git sshd ...
yum update

Step 1. yum install java-11-openjdk-devel

Step 4: wget https://updates.jenkins.io/download/war/2.401.3/jenkins.war
conda create -n env38 python=3.8

Step 5: Activate Environment. ...
conda activate env38

Step 6: Install Packages.
conda install numpy

```
## install python by conda
```
On source machine
1. Open your terminal and create a new environment using the command 
conda create -n offline_env python=3.8. 
