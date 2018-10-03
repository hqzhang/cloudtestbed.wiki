
1. install docker 
'''
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
  sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
  sudo apt-get -y update
  apt-cache policy docker-ce
  sudo apt-get install -y docker-ce
  sudo usermod -aG docker $USER
'''
2. access mysql at 172.17.0.2
'''
docker run --name myadmin  -d  -p 8899:80 \
       -e  PMA_HOSTS=172.17.0.2,127.0.0.1  \
       phpmyadmin/phpmyadmin
'''
3. access with brawser
'''
 curl http://localhost:8899
'''