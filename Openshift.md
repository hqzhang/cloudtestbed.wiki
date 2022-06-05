# openshift(kubernetes) command
```
oc apply -f myfile.yaml. # create or update myfile.yaml dont use create one.

oc create -f myfile.yaml. # just create new myfile.yaml

oc export svc/loki-grafana # create route to expose 

kc export 


```

# install loki+grafana
```
ns=my-project
region=east
sa=loki
echo "login cluster"
ibmcloud oc cluster config -q -c logs-dev-us-${region}-cluster  --admin

echo "set scc"
oc adm policy remove-scc-from-user -z $sa -n my-project
oc adm policy remove-scc-from-user -z $sa-grafana -n my-project

oc adm policy add-scc-to-user anyuid -z ${sa}         -n ${ns}
oc adm policy add-scc-to-user anyuid -z ${sa}-grafana -n ${ns}


echo "view scc"
oc adm policy who-can use scc anyuid

echo "cleanup project"
helm uninstall loki
helm uninstall loki-grafana
#helm uninstall loki-promtail
echo "wait 20 seconds"
sleep 20

echo "install loki.."
helm upgrade --install loki --namespace=loki grafana/loki

echo "instakk grafana.."
helm install loki-grafana grafana/grafana --set grafana.securityContext.fsGroup=65533,grafana.securityContext.runAsUser=1000740001

#echo "install promtail.."
#helm install loki-promtail grafana/promtail

#install stack=FLG
#helm install loki-stack grafana/loki-stack \
#      --values config.yaml -n my-project \
#      --set grafana.securityContext.fsGroup=65533,grafana.securityContext.runAsUser=1000740001

echo "expose grafana"
oc delete route/loki-grafana
oc export svc/loki-grafana

echo "get admin pass.."
kubectl get secret --namespace $ns loki-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

echo "port-forward if expose doesnot work"
#kubectl port-forward --namespace $ns service/loki-grafana 3000:80
```
#Statfulset Usage
```
How to use statefulset in database etc.

```
#PVC USage
```
How to use pvc in oc , we will try that for example jenkins

1.create a PVC without pv
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
    name: nginx-hq
spec:
    accessModes:
    - ReadWriteOnce
    resources:
      requests:
        storage: 1Gi

2. Use PVC
apiVersion: v1
kind: Pod
metadata:
  name: mypod1
spec:
  containers:
    - name: myfrontend
      image: nginx
      volumeMounts:
      - mountPath: "/var/www/html"
        name: mypd
  volumes:
    - name: mypd
      persistentVolumeClaim:
        claimName: nginx-hq
3. Create NFS pv
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mypv0011
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce
  nfs:
    path: /Users/hongqizhang/data
    server: 192.168.0.11
  persistentVolumeReclaimPolicy: Recycle

```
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
# openshift deployconfig
```
1. create a dockerfile
FROM nginx:stable
# support running as arbitrary user which belogs to the root group
RUN chmod g+rwx /var/cache/nginx /var/run /var/log/nginx
# users are not allowed to listen on priviliged ports
RUN sed -i.bak -e 's/listen\( *\)80;/listen 8081;/' -e 's/listen\(.*\)80;//' /etc/nginx/conf.d/default.conf
EXPOSE 8081
# comment user directive as master process is run as user in OpenShift anyhow
RUN sed -i.bak 's/^user/#user/' /etc/nginx/nginx.conf

2. build and deploy
myapp=wavecloud/nginx-openshift
docker build -f Dockerfile -t $myapp  .
docker login -uzhanghongqi -p
docker push $myapp

oc new-app $myapp --name nginx-oc -l name=dcnginx
oc expose svc $myapp --port=$myport #for http
#for https:
oc create route edge --service=$myapp --port=$myport \
    --cert=wavecloud.crt \
    --key=wavecloud.key \
    --ca-cert=wavecloud.crt \
    --hostname=nginx-myproject.127.0.0.1.nip.io

3.verification
myroute=$(oc get route --selector app=$myapp |awk 'FNR == 2 {print $2}')
echo $myroute
res="Welcome to nginx"
result=$(curl  -k https://$myroute |grep "Welcome to nginx!")

4. export template and kubemodel
oc export dc,is,svc,route --as-template=nginx-templete -l name=dcnginx > mytemplate
oc export svc,route,is,dc  -l name=dcnginx. >mykubemodel

5. clean all
oc delete all -l name=dcnginx

6. deploy with kubemode and template 
oc create -f projectkube.yaml
or
oc process -f projecttemp.yaml | oc create -f -

7. verify again
oute=$(oc get route --selector app=$myapp |awk 'FNR == 2 {print $2}')
curl http://$route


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
