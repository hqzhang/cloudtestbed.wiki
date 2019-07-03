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