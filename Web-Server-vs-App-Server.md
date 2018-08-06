```
1.install web server
sudo apt update -y;
sudo apt install apache2 -y;
sudo systemctl stop apache2.service;
sudo systemctl start apache2.service;
sudo systemctl enable apache2.service;

2. install mySQL
apt-get install mysql-server mysql-client -y
mysql -u root -p
create database drupaldb;
create user drupaluser@localhost identified by 'drupaluser@';
grant all privileges on drupaldb.* to drupaluser@localhost identified by 'drupaluser@';
flush privileges;
exit

```