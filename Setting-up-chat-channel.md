## Install [Node.js](https://github.com/joyent/node/wiki/Installation) and NPM

Read [[https://github.com/isaacs/npm/blob/master/doc/faq.md#readme]]

## Install [Redis](http://redis.io/download)

Read [[http://jimneath.org/2011/03/24/using-redis-with-ruby-on-rails.html]]

## Install Juggernaut

npm install -g juggernaut (-g flag installs globally) 

bundle install (Juggernaut is added in Gemfile)

## Start Redis

'redis-server'
 
or

~/redis-2.2.2/src/redis-server (on local machine)

## Start Juggernaut

On server: look into [[http://kevin.vanzonneveld.net/techblog/article/run_nodejs_as_a_service_on_ubuntu_karmic/]]

'juggernaut'

## Start roster

'bundle exec rake roster:start RAILS_ENV=production'