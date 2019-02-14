* First, clone the repository using:
    git clone git@github.com:avitus/Memverse.git
* Run 'bundle install'
* Install MySQL: `sudo apt-get install mysql-server mysql-client libmysqlclient-dev`
* Run `bundle exec rake db:setup`
* Run `bundle exec rake utils:create_uberverses`
* Install redis and start `redis-server` (Only necessary while running Split A/B testing)

How to make Users on the Local Site Admins
* First you find the object and save it in an object variable. (Example: `@user = User.first` or `@user = User.where(:name => "Test")`.)
* Then you change the admin attribute: `@user.admin = true`
* Then you save changes: `@user.save`

To add any other roles:
* r = Role.find(3)
* User.find(2) = [r]

