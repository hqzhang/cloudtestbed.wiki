#Openshift(oc) Installation
```
brew update
brew install openshift-cli
oc version
#config 
docker->preference->daemon set 172.30.0.0/16 and restart
oc cluster up
#brawser
http://127.0.0.1:8443
```
# a real application
```
 set -x
 set -x
 echo "login and project"
 oc login -u=hongqi.zhang -p=Passw0rd1
 oc project hq-project;
 IMAGE=mysecondtest

 echo "clean old stuff"
 oc delete all -l name=builddrup;
 oc delete all -l name=deploydrup;
 oc delete all -l name=buildsql;
 oc delete all -l name=deploydrup;

 echo "build mysql image"
 rm -rf Dockerfile;
 cp sqlDockerfile Dockerfile
 oc new-build --strategy docker --binary  --name testsql -l name=buildsql;
 oc start-build testsql --from-dir . --follow;

 echo "build mydrupal image"
 rm -rf Dockerfile;
 cp drupDockerfile Dockerfile
 oc new-build --strategy docker --binary  --name mydrupimg -l name=builddrup;
 oc start-build mydrupimg --from-dir . --follow;


 echo "deploy mysql and drupal"
 oc new-app testsql -l name=deploysql \
    -e MYSQL_ROOT_PASSWORD=pass123456 \
    -e MYSQL_USER=drupaluser          \
    -e MYSQL_PASSWORD=pass123456      \
    -e MYSQL_DATABASE=drupaldb    

 oc new-app mydrupimg -l name=deploydrup;
 oc expose svc/testsql;
 oc expose svc/mydrupimg;

 echo "verification and test";
 myroute=$(oc get route |grep secontest|awk '{print $2}')
 
 
 curl http://${myroute}/drupal

```
