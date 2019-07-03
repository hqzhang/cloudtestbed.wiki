# Config reverse proxy(incomimg)
```
server (
   listen 80
   location /some/path/ {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_pass http://localhost:8000;
}
)
```
# config forward proxy(outgoing)
```
server {
    listen       8888;
    location / {
        resolver 8.8.8.8; # may or may not be necessary.
        proxy_pass http://$http_host$uri$is_args$args;
    }
}
```

# Config file server
```
File server is a good way to shared file to other. One can download a file use wget or curl to down a file after setup the server.
1. install nginx or appach2.
   sudo apt install nginx
   sudo apt install apache2

2. For apache2, create directory for files
   mkdir /var/www/html/mydir/
   notice: apache2 config file tuple below: DocumentRoot /var/www/html

3. For nginx, create directory for files
   mkdir /usr/share/nginx/html/mydir/
   notice:root /usr/share/nginx/html in ngnix config file below.

4. put file test.txt into directory mydir and then
   view: http://localhost:80/mydir
   download wget http://localhost:80/mydir/text.txt
```
# set nginx config file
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
6. apache2 config file
  ```
   1) main config file: /etc/apache2/apache2.conf
     IncludeOptional conf-enabled/*.conf
     # Include the virtual host configurations:
     IncludeOptional sites-enabled/*.conf
     # Include the modules installed
     IncludeOptional mods-enabled/*.conf
     command: a2enconf  a2enmod a2ensite 
     Copy stuff from dir: xxxx-available into dir: xxxx-enabled
   2) include file: /etc/apache2/site-enableed/000-default.conf
   <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
   </VirtualHost>
```
7. config reverse proxy(incomimg)
```
server (
   listen 80
   location /some/path/ {
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_pass http://localhost:8000;
}
)
```
8. config forward proxy(outgoing)
```
server {
    listen       8888;
    location / {
        resolver 8.8.8.8; # may or may not be necessary.
        proxy_pass http://$http_host$uri$is_args$args;
    }
}
```

