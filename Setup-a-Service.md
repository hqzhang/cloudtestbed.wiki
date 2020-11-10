#How to setup service in Ubuntu

````
#config a service


#restart a service
systemctl restart jenkins-lts
service jenkins-lts restart
````
#How to setup service in MacOS
```
#config a service


#restart a service
launchctl load /usr/local/Cellar/jenkins-lts/2.235.1/homebrew.mxcl.jenkins-lts.plist 
brew services restart jenkins-lts
```