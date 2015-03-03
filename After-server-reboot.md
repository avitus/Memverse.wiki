## tldr

    sudo memcached -u nobody -d -m 512  # Starts automatically as of Nov 2013
    bundle exec rake ts:index RAILS_ENV=production
    bundle exec rake ts:start RAILS_ENV=production

    Note: need to perform a deploy to start Sidekiq via Capistrano.
    Might be able to start with: bundle exec sidekiq -e production


   

