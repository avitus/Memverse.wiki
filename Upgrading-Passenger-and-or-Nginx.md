First, check for update to Nginx source code

1. cd /opt/
2. sudo wget http://nginx.org/download/nginx-1.4.2.tar.gz  (Check version number, was 1.4.2 as of Aug 2013)
3. tar -zxvf nginx*

Steps to upgrade Passenger:

1. sudo passenger-install-nginx-module
2. Choose the following option 2. No: I want to customize my Nginx installation. (for advanced users)
3. Source code is located at: /opt/nginx-1.4.2
4. Use default prefix directory: /opt/nginx
5. Add following modules: --with-http_gzip_static_module --with-http_ssl_module (now default)

Restart Nginx

1. kill -HUP $( cat /opt/nginx/logs/nginx.pid ) -- if no change to Nginx and only reloading nginx.conf (This seems to regularly crash server!)
2. reboot server if Nginx was upgraded

Reload Nginx

1. /etc/init.d/nginx reload  <-- this is the preferred method as of Nov 2013

