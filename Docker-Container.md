Before I use virtual machine to delivery our applications and development environment,
Right now I can use lightweight virtual machine: docker container to do the same things.

1. Install Docker

  apt-get install apt-transport-https ca-certificates
  apt-key adv \
                --keyserver hkp://ha.pool.sks-keyservers.net:80 \
                --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
  echo "deb https://apt.dockerproject.org/repo ubuntu-trusty main" | tee /etc/apt/sources.list.d/docker.list
  apt-cache policy docker-engine
  apt-get install -y linux-image-extra-$(uname -r) linux-image-extra-virtual
  apt-get install -y docker-engine=1.10.3-0~trusty
  usermod -a -G docker vagrant

2. Docker command
   1) docker run -it --name "mycontainer" ubuntu:latest   //run container as interactive
   2) docker run -dt --name "mycontainer" ubuntu:latest   //run container as background
   3) docker exec -it containerId bash                    //run command inside container
   3) docker ps -a                                        //check running status                
   4) docker network create -d bridge my-bridge-network   //create a network
   5) docker build -t name:tag -f dockerfile              //create docker image
   6) docker volume create my-vol                           //create a docker volume

3. How to run a binary
   1) start a service/ use command line to run that
   2) wrap binary into container image, and docker run it
   3) use docker compose to run it