# Weblogic installation
```
1)install jdk-8
 i)wget https://www.oracle.com/webapps/redirect/signon?nexturl=https://download.oracle.com/otn/java/jdk/8u281-b09/89d678f2be164786b292527658ca1605/jdk-8u281-linux-x64.tar.gz
 ii)tar -xvf jdk-8u281-linux-x64.tar.gz
 iii)sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.8.0_281/bin/java 1
 iv)sudo update-alternatives --config java

2)install weblogic 12
 i) https://www.oracle.com/webapps/redirect/signon?
wget https://download.oracle.com/otn/nt/middleware/12c/122140/fmw_12.2.1.4.0_wls_quick_Disk1_1of1.zip
 ii)unzip fmw_12.2.1.4.0_wls_quick_Disk1_1of1.zip
iii) java -jar fmw_12.2.1.4.0_wls_quick.jar to create wls* dir
iv) wls12214/oracle_common/common/bin/config.sh. to get Weblogic with pass weblogic/axxxxx
3) start weblogic
./wls12214/user_projects/domains/base_domain/startWebLogic.sh to get http
6) http://localhost:7001/console/console.portal?_nfpb=true
7) login weblogic/axxxx
```
# Web logic deploy
```
 1) set classpath
    export CLASSPATH=/home/hongqi/workspace/wls12214/wlserver/server/lib/weblogic.jar
 2) deploy remotely
    java weblogic.Deployer -adminurl t3://192.168.0.106:7001    \
                           -user weblogic -password axxx  \
                           -deploy ./EnterpriseHelloWorld.ear  \
                           -remote -upload
Works!!!
 3) java weblogic.Deployer -adminurl t3://localhost:8001 \
                           -username weblogic -password password123 \
                           -deploy -name warfilename \
                           -targets AdminServer \
                           -source C:\apps\sample.war 
 4) java weblogic.Deployer -adminurl t3://localhost:7001 -username web logic -password axxxx -upload -library -targets AdminServer -deploy -s
```