Redeploy to start searchd 

or 

ssh into server and 'rake ts:start RAILS_ENV=production'

If problems starting searchd then try:

'rake ts:config RAILS_ENV=production'

***

Login as root user:

memcached -vv

redis-2.2.2/src/redis-server redis-2.2.2/redis.conf &

cd ~/local/node/bin

nohup ./node ../lib/node/.npm/juggernaut/2.0.2/package/server.js &