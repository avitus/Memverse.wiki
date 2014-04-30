## tldr

    sudo memcached -u nobody -d -m 512  # Starts automatically as of Nov 2013
    bundle exec rake ts:index RAILS_ENV=production
    bundle exec rake ts:start RAILS_ENV=production

    Note: need to perform a deploy to start Sidekiq via Capistrano.
    Might be able to start with: bundle exec sidekiq -e production


    
## Full explanation

Redeploy to start searchd 

or 

ssh into server and 

    
    bundle exec rake ts:start RAILS_ENV=production

If problems starting searchd then try:

    bundle exec rake ts:index RAILS_ENV=production
    bundle exec rake ts:config RAILS_ENV=production # probably not necessary as 'ts:index' generates config


Login as root user:

    DH:   memcached -vv (Seems to start automatically ... check with 'top')
    Lion: memcached -d

    DH:   redis-2.2.2/src/redis-server redis-2.2.2/redis.conf &
    Lion: sudo /etc/init.d/redis-server start &


As regular user (only after starting redis):

    DH:   forever start local/lib/node_modules/juggernaut/server.js
    Lion: forever start /usr/local/bin/juggernaut


How to launch services at boot: http://embraceubuntu.com/2005/09/07/adding-a-startup-script-to-be-run-at-bootup/