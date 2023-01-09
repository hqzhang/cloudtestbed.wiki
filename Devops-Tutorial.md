# Kubernetes(kind) etc
```
1. docker install ( centos or ubuntu)
   curl -fsSL https://get.docker.com/ | sh
   (curl -fsSL https://download.docker.com/liunx/ubuntu/grg | sudo apt-key add - && \
   sudo add-apt-repository "deb [arch=amd64] https:///download.docker.com/linux/ubuntu $(ls_release -cs) stable" && \
   sudo apt-get install docker-ce -y)


2. kubectl install
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" &&\
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

3. kind install
    curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.17.0/kind-linux-amd64
    chmod +x ./kind
    sudo mv ./kind /usr/local/bin/kind
    (install using: go install sigs.k8s.io/kind@v0.17.0)

4. Create cluster
   Kind create cluster

5. Verify cluster
   kind get cluster&& kc cluster-info --context kind-kind

6. Create application
  image=wavecloud/nginx-std
  port=8081
  app=nginx
  kubectl create deployment $app --image=$image --port=$port
  kubectl expose deployment $app --target-port=$port --type=NodePort

7. expose port
  kubectl port-forward svc/nginx  8888:$port &

8. verify
  curl localhost:8888
```

# Website vs Appsite
```
Website is container holding html files while appsite container holding java war file.
website can use ngix or github to hold html.

1. create index.html in repo
<html>
 <head>
 </head>
 <body>
   <h1>Hello Emily<h1>
 </body>
</html>

2. open repo setting and click pages
https://github.com/hqzhang/welcom/settings/pages

3. verify the website ready
https://hqzhang.github.io/welcom/

4. install nginx
   sudo yum install epel-release
   sudo yum install nginx
   
5. modify /usr/share/nginx/html/index.html
   sed -i.bak -e 's/Welcome/Welcome HONGQI/' /usr/share/nginx/html/index.html

6. modify config
   sed -i.bak -e 's/listen\( *\)80;/listen 8081;/' -e 's/listen\(.*\)80;//' /etc/nginx/conf.d/default.conf #change listening port
   sed -i.bak 's/^user/#user/' /etc/nginx/nginx.conf. #comment user
7. restart nginx
   sudo systemctl start nginx
8. verify the websie ready
  http://localhost:8081

```
# Github Etc
```
create a github repo
1. create github account: https://github.com/

2. create github repo: https://github.com/hqzhang/cloudtestbed.git

install git client
3. install gitbash(windows) or git(mac/linux):https://git-scm.com/downloads

generate ssh key pair(id_rsa&id_rsa.pub)
4. generate ssh key :ssh-keygen -t rsa -b 4096 -C

set pub key to github
5. copy ~/.ssh/id_rsa.pub to github account

6. git clone repo
  git clone git@github.com:hqzhang/cloudtestbed.git

download and modify repo 
7. git checkout -b new-branch

8. modify existing file

9. git add -u .

10.git commit -m "first change"

11.git push -u origin new-branch

create pull request and merge to main
12. create pull request in github

13. review code and merge in github

14. end
```

# VirtualBox Etc
```
1. install virtualbox on host 
   https://download.virtualbox.org/virtualbox/7.0.4/VirtualBox-7.0.4-154605-Win.exe
2. download centos-7 iso
   https://ftp.riken.jp/Linux/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-2009.iso

create centos7 virtual machine
3. open virtualbox and new a centos7 machine: put centos7 iso file

4. set centos7 password and install it.

set centos7 networking
5. in virtualbox setting--network: add bridge and host-only adaptor

6. restart centos7 and change /etc/sysconfig/network-scripts/ifcfg-enp0s3: onboot=Yes

7. restart centos7 and ip come out

access centos7 virtual machine
8. on gitbash , ssh root@192.168.2.102 input pass

9. mkdir .ssh and put id_rsa.pub into file: authorized_keys

10.then ssh root@192.168.2.102 directly no need pass

11. end
```

# Docker Etc
```
install docker daemon
1. sudo yum check-update on Centos7 machine

2. curl -fsSL https://get.docker.com/ | sh

start docker daemon
3. sudo systemctl start docker

4. sudo systemctl status docker

5. sudo systemctl enable docker

set docker command without sudo
6. sudo usermod -aG docker $(whoami)

7. view docker: docker ps

run a nginx server using docker
8. run docker: docker run -p 80:80 nginx

verify nginx server is running
9. check running: curl localhost:8081
10. create Dockerfile:
FROM nginx:stable
############
# support running as arbitrary user which belogs to the root group
RUN chmod g+rwx /var/cache/nginx /var/run /var/log/nginx

# change welcome page 
RUN sed -i.bak -e 's/Welcome/Welcome HONGQI/' /usr/share/nginx/html/index.html
#COPY index.html /usr/share/nginx/html/index.html
# users are not allowed to listen on priviliged ports
RUN sed -i.bak -e 's/listen\( *\)80;/listen 8081;/' -e 's/listen\(.*\)80;//' /etc/nginx/conf.d/default.conf
EXPOSE 8081

# comment user directive as master process is run as user in OpenShift anyhow
RUN sed -i.bak 's/^user/#user/' /etc/nginx/nginx.conf
11. docker build  -t myngix .
12. docker run -p 8081:8081 nginx
13. verify:
    ipaddress:8081
10.end
```
# Kubernetes(kind) etc
```
1. docker install ( centos or ubuntu)
   curl -fsSL https://get.docker.com/ | sh
   (curl -fsSL https://download.docker.com/liunx/ubuntu/grg | sudo apt-key add - && \
   sudo add-apt-repository "deb [arch=amd64] https:///download.docker.com/linux/ubuntu $(ls_release -cs) stable" && \
   sudo apt-get install docker-ce -y)


2. kubectl install
   curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" &&\
   sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

3. kind install
    curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.17.0/kind-linux-amd64
    chmod +x ./kind
    sudo mv ./kind /usr/local/bin/kind
    (install using: go install sigs.k8s.io/kind@v0.17.0)

4. Create cluster
   Kind create cluster

5. Verify cluster
   kind get cluster&& kc cluster-info --context kind-kind

6. Create application
  image=wavecloud/nginx-std
  port=8081
  app=nginx
  kubectl create deployment $app --image=$image --port=$port
  kubectl expose deployment $app --target-port=$port --type=NodePort

7. expose port
  kubectl port-forward svc/nginx  8888:$port &

8. verify
  curl localhost:8888
```

# Jenkins Etc
```
1. install jenkins:https://www.jenkins.io/download/thank-you-downloading-windows-installer-stable

2. create a slave on centos with IP address & pass

3. create a Jenkinsfile file and agent name centos7 on repo

4. create a jenkins job pipeline and put repo url with pass

5. create credentialID for repo id and pass 

6. start run jenkins job and pipeline is running on centos7

7

8.end

```











```