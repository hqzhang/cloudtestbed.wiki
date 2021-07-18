Nexus Usage
```
0. Nexus Configuration

1. Maven configuration

2. Docker push and pull

3. Package push and pull

```
Nexus Installation
```
1. Nexus Usage
1)download and unzip
  Cd /opt
  Wget https://download.sonatype.com/nexus/3/latest-unix.tar.gz
  Tar xvzf 
 2) add symbol link
   chmod -R 755 latest-unix
   Rm nexus
   Ln -s latest-unix nexus
 3) start nexus
   sudo su - nexus_admin_fcpl_s 
   ./nexus start (NOT service)
 4) change config
    Vim /opt/nexus/bin/nexus.vmoptions
     -XX:LogFile=/var/log/nexus3/jvm.log
     -Dkaraf.data=/AppData1/sonatype-work/nexus3
     -Djava.io.tmpdir=/AppData1/sonatype-work/nexus3/tmp
  5) chown
     Chown -R nexus_admin_fcpl_s:"domain users" latest-nexus blobs
     Rm -f sonatype-work
     Vim /.bashrc
     Export NEXUS_HOME=/opt/nexus
     Vim /opt/nexus/bin/nexus.rc
     run_as_user="nexus_admin_fcpl_s"

 
  6) add symbol link
   Ln -s /opt/nexus/bin/nexus /etc/init.d/nexus
   Chkconfig--add nexus
Chkconfig--list nexus

  5) config proxy
    Vim /opt/rh/nginx16/root/etc/nginx/nginx.conf
    Server{
      Listen 443 ssl;
      server_name fcs4lnexure01.bocad.bank-banque-canada.ca
      Location/{
       proxy_pass http://127.00.1:8082

      }
      Location/nexus {
       proxy_pass http://127.0.0.1:8081
}}
    Server {
     Listen 8443 ssl;
     server_name fcs4nexure01....
       Location/ { :8083}
      }
    Server {
     Listen 9443 ssl;
     server_name fcs4nexure01....
       Location/ { :8883}

2. Nexus maintenance
  1)Service nexus status
   Service nginx16-nginx
 
  2) stop
   sudo service nexus stop

  3) config symbol link
    cd /AppData/sonartype-work/nexus3/blobs/
    Ls -al
    sudo Rm docker-images
    Ls -s /AppData_NFS/sonatype-work/nexus3/blobs/docker-images docker-images
  4) sudo service nexus start

  5) run reconcile comp db from blob store----2h10min
  6) run rebuild repository browse----1min45sec

  7) repo RelMng/RMtools/nextTest
     Run input id/passwork and release
 ``` 
