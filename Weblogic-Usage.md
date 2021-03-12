# Weblogic installation
```
1)wget https://www.oracle.com/webapps/redirect/signon?nexturl=https://download.oracle.com/otn/nt/middleware/12c/122140/fmw_12.2.1.4.0_wls_quick_Disk1_1of1.zip
2)unzip it; cd into
3) java -jar fmw_12.2.1.4.0_wls_quick.jar to create wls* dir
4) wls12214/oracle_common/common/bin/config.sh. to get Weblogic with pass weblogic/a568Pqt123
5) ./wls12214/user_projects/domains/base_domain/startWebLogic.sh to get http
6) http://localhost:7001/console/console.portal?_nfpb=true
7) login weblogic/a568Pqt123
```
# Web logic deploy
```
 1) set CLASSPATH=/home/hongqi/weblogic.jar
    set CLASSPATH=/Users/hongqizhang/Downloads/fmw_12.2.1.4.0_wls_quick_Disk1_1of1/wls12214/wlserver/server/lib/weblogic.jar
//From remote
export CLASSPATH=/home/hongqi/workspace/wls12214/wlserver/server/lib/weblogic.jar
java weblogic.Deployer -adminurl t3://192.168.0.106:7001    \
                           -user weblogic -password a568Pqt123  \
                           -deploy ./EnterpriseHelloWorld.ear  \
                           -remote -upload
Works!!!
 
//From normal
 3) java weblogic.Deployer -adminurl t3://localhost:8001 \
                           -username weblogic -password password123 \
                           -deploy -name warfilename \
                           -targets AdminServer \
                           -source C:\apps\sample.war 

 4) java weblogic.Deployer -adminurl t3://localhost:7001 -username web logic -password a568Pqt123 -upload -library -targets AdminServer -deploy -s
```