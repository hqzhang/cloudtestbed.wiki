# AWS vs OS
```
1)dashboard     Console vs Horizon
2)orchestration Cloudformation vs Head
3)database      RDS    vs  Trove
4) Object storage
Store files: media, documents, images etc
               Swift   vs   S3 - Simple Storage Service
5) Block storage
Create virtual disk drives (volumes). 
               Cinder    vs  EBS - Elastic Block Storage
5) Identity    Keystone  vs  IAM 
6) Security    keypair/securitygroup vs keypair/security``
7) monitoring  Ceilometer  vs Cloudwatch
8) networking  Neutron .   vs VPC
9) Compute .   Glance   vs AMI
```
Use a daemon/service can garentee an app always running, there are two kind of service used in ubuntu system are described as following:

1) Upstart Service
```
```
2) Systemd Service
```
1. Create a script or executable file test_service
DATE=`date '+%Y-%m-%d %H:%M:%S'`
echo "Example service started at ${DATE}" | systemd-cat -p info
while :
do
echo "Looping...";
sleep 30;
done
2. Copy the script to /usr/bin with executable: 
3. Create a Unit file as a systemd service: 
    vim /lib/systemd/system/myservice.service
[Unit]
Description=Example systemd service.
[Service]
Type=simple
ExecStart=/bin/bash /usr/bin/test_service.sh
[Install]
WantedBy=multi-user.target

4. Copy the unit file to /etc/systemd/system with permissions:
   /etc/systemd/system/myservice.service with 644
5. start service
    systemctl myservice start

```