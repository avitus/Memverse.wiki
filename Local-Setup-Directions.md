* First, clone the repository using:
    git clone git@github.com:avitus/Memverse.git
* Run 'bundle install'
* Install MySQL: `sudo apt-get install mysql-server mysql-client libmysqlclient-dev`
* Start the server: mysql.server start
* Install NodeJS using NVM
* Run `bundle exec rake db:setup`
* Run `bundle exec rake utils:create_uberverses`
* Install redis and start `redis-server &`

To add any other roles:
* r = Role.find(3)
* User.find(2) = [r]

