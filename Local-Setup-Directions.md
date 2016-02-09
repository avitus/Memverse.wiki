Below are directions for setting up Memverse on a local machine. If you use Windows, the easiest way to do this is probably to install VMware Player (there are free and paid versions) or Oracle's VirtualBox. Using one of these virtualization software or something like them, you can setup a virtual Linux computer. For information on how to setup Ubuntu (virtual or otherwise) to work with rails development, please see this useful article: [[http://ryanbigg.com/2010/12/ubuntu-ruby-rvm-rails-and-you/]]. (Note: The blog post does not seem to mention that a MySQL client and server package must also be installed. e.g. `sudo apt-get install mysql-client mysql-server`)

* First, clone the repository using:
    git clone git@github.com:avitus/Memverse.git
* Run 'bundle package --all --path vendor/cache'
* Create a config/database.yml file with the following:

===
    development:
      adapter: mysql2
      encoding: utf8
      database: memverse_development
      username: root
      password: [your password]
      pool: 5
      host: localhost
      socket: /var/run/mysqld/mysqld.sock  
      reconnect: true

    test:
      adapter: sqlite3
      database: db/test.sqlite3
      pool: 5
      timeout: 5000 

* Create config/initializers/secret_token.rb with the following (you can change the tokens if you like — we use different ones on the server, this is just to make it easy):

===
    # Be sure to restart your server when you modify this file.
    
    # Your secret key for verifying the integrity of signed cookies.
    # If you change this key, all old signed cookies will become invalid!
    # Make sure the secret is at least 30 characters and all random,
    # no regular words or you'll be exposed to dictionary attacks.
    MemverseApp::Application.config.secret_token    = '9&-9UmoAl?wmgp)~?TDZ#w|uq={aY=Qer3Z<^uB/;B,g+ VuI;V)Cx@bR{_>->r2L-NM.*<R}x))Q1z$WRmqUU:GshQ&5y%[N@6+G9H|*r<m=dSw>A2]@b-4!aj{Zo|C'
    MemverseApp::Application.config.secret_key_base = 'UvrfrC|Qz215,b5z2b2eFIUpDC?:tTC=_)2jiUu|%ql;b_tLH3 (g)|Li^@a HPS;YyR*i w,ySjLV/J2@yh:Lh|*;P!<T{+nEZigb&m(`Z&Mr:ui+Y[Il-p-f-@b|K.'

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

