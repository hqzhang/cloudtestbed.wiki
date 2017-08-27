File server is a good way to shared file to other. One can download a file use wget or curl to down a file after setup the server.
1. install nginx or appach2.
   sudo apt install nginx
   sudo apt install apache2

2. For apache2, create directory for files
   mkdir /var/www/html/mydir/

3. For nginx, create directory for files
   mkdir /usr/share/nginx/html/mydir/

4. put file test.txt into directory mydir and then
   view: http://localhost:80/mydir
   download wget http://localhost:80/mydir/text.txt

5. nginx config file
```
   1) main config file:  /etc/nginx/ngin.conf
   http {
        ........
        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/default
        }
    2) subconfig file: /etc/nginx/sites-enabled/default
    server {
       listen 8000 default_server;
        listen [::]:8000 default_server ipv6only=on;

        root /usr/share/nginx/html;
        index index.html index.htm;
        autoindex on;
        ......
   }
```