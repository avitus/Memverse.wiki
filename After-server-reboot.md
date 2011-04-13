Redeploy to start searchd

Login as root user:

redis-2.2.2/src/redis-server redis-2.2.2/redis.conf &

cd ~/local/node/bin

nohup sudo ./node ../lib/node/.npm/juggernaut/2.0.2/package/server.js &