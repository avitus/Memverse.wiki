# Linode

Nginx
- Config: /opt/nginx/conf
- Version: 1.9.11

Monit (for monitoring)
- Configuration: /etc/monit/monitrc
- Log file: /var/log/monit.log

Memcached
- Config: /etc/memcached.conf
- Memory allocation: 1024MB

Redis
- Current version: 3.2.0
- Configuration: /etc/redis/redis.conf
- Log file: /var/log/redis.log
- Executable: /usr/local/bin/redis-server

# Digital Ocean

MySQL
 - Version: 5.7.20

Nginx
- Config: /etc/nginx/conf
- Version: 1.10.1
- access_log: /var/log/nginx/access.log
- error_log: /var/log/nginx/error.log

Passenger

- error_log: /var/log/nginx/error.log

Memcached
- Config: /etc/memcached.conf
- Memory allocation: 1024MB
- Log: /var/log/memcached.log

Redis
- Config: /etc/redis
- Startup: /etc/systemd/system/redis.service
- Data file: /var/lib/redis/
- Set to start automatically at server boot

Realm Object Server
- Config: /etc/realm
- Log: /var/log/realm-object-server.log


