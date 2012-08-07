## Install [Node.js](https://github.com/joyent/node/wiki/Installation) and NPM

This post is a good refresher on Node.js: http://blog.nodejitsu.com/npm-cheatsheet

On server: install from source with the following commands (note: this includes NPM, the package manager for Node.js)

1. wget http://nodejs.org/dist/v0.8.1/node-v0.8.1.tar.gz (get latest version from nodejs.org)
2. tar -zxf node-v0.8.1.tar.gz
3. cd node-v0.8.1
4. ./configure
5. make
6. sudo make install

On local machine:

It is best to install node and npm globally into /usr/local/
Following the instructions above seems to achieve this.

Check installed versions with: _'node -v'_ and _'npm -v'_

## Install [Redis](http://redis.io/download)

Read [[http://jimneath.org/2011/03/24/using-redis-with-ruby-on-rails.html]]

## Install Juggernaut

On server: sudo npm install -g juggernaut (-g flag installs globally) 

bundle install (Juggernaut is added in Gemfile)

## Update to Latest version of Forever

npm install forever -g

## Start Redis

'redis-server'
 
or

~/redis-2.2.2/src/redis-server (on local machine)

## Start Juggernaut

On server: look into [[http://kevin.vanzonneveld.net/techblog/article/run_nodejs_as_a_service_on_ubuntu_karmic/]]

'juggernaut'

## Start roster

'bundle exec rake roster:start RAILS_ENV=production'