## Install [Node.js](https://github.com/joyent/node/wiki/Installation) and NPM

## Install [Redis](http://redis.io/download)

## Install Juggernaut

npm install juggernaut  

bundle install (Juggernaut is added in Gemfile)

## Start Redis

'redis-server'

## Start Juggernaut

'juggernaut'

To start in production environment use:

Login as root user:

redis-2.2.2/src/redis-server redis-2.2.2/redis.conf &
nohup sudo ./node ../lib/node/.npm/juggernaut/2.0.2/package/server.js &