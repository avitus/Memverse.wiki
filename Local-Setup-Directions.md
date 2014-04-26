Below are directions for setting up Memverse on a local machine. If you use Windows, the easiest way to do this is probably to install VMware Player (there are free and paid versions) or Oracle's VirtualBox. Using one of these virtualization software or something like them, you can setup a virtual Linux computer. For information on how to setup Ubuntu (virtual or otherwise) to work with rails development, please see this useful article: [[http://ryanbigg.com/2010/12/ubuntu-ruby-rvm-rails-and-you/]]. (Note: The blog post does not seem to mention that a MySQL client and server package must also be installed.)

* First, clone the repository using:
    git clone git@github.com:avitus/Memverse.git
* Run 'bundle install'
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

* Create config/initializers/secret_token.rb with the following (you can change the tokens if you like — we use different ones on the server, this is just to make it easy):

===
    # Be sure to restart your server when you modify this file.
    
    # Your secret key for verifying the integrity of signed cookies.
    # If you change this key, all old signed cookies will become invalid!
    # Make sure the secret is at least 30 characters and all random,
    # no regular words or you'll be exposed to dictionary attacks.
    MemverseApp::Application.config.secret_token    = '9&-9UmoAl?wmgp)~?TDZ#w|uq={aY=Qer3Z<^uB/;B,g+ VuI;V)Cx@bR{_>->r2L-NM.*<R}x))Q1z$WRmqUU:GshQ&5y%[N@6+G9H|*r<m=dSw>A2]@b-4!aj{Zo|C'
    MemverseApp::Application.config.secret_key_base = 'UvrfrC|Qz215,b5z2b2eFIUpDC?:tTC=_)2jiUu|%ql;b_tLH3 (g)|Li^@a HPS;YyR*i w,ySjLV/J2@yh:Lh|*;P!<T{+nEZigb&m(`Z&Mr:ui+Y[Il-p-f-@b|K.'


* Run `rake db:setup`
* Run `bundle exec rake utils:create_uberverses`
* Install redis and start `redis-server` (Only necessary while running Split A/B testing)

How to make Users on the Local Site Admins
* First you find the object and save it in an object variable. (Example: `@user = User.first` or `@user = User.where(:name => "Test")`.)
* Then you change the admin attribute: `@user.admin = true`
* Then you save changes: `@user.save`

Old Instructions

* Create a MySQL database called 'memverse_development' on your local machine.

    mysqladmin -u root -p create memverse_development

After creating DB but before running migrations:

    mysql -u root -p[password] memverse_development < iso_country_list.sql
    mysql -u root -p[password] memverse_development < iso_us_states.sql
    mysql -u root -p[password] memverse_development < memverse_quests.sql
    rake db:migrate
    rake db:seed
    rake bloggity:bootstrap_db
    rake bloggity:bootstrap_bloggity_assets

* Setup the chat channel per directions on this page: [[Setting up chat channel]]
* Add yourself as an administrator: First, in mysql, run `INSERT INTO roles VALUES (1, "admin");` then run `INSERT INTO roles_users VALUES (1, 1);`. The first command adds the role with the ID of 1 and the value of "admin"; the second gives the role ID of 1 to the user with the ID of 1. You can adapt these commands as needed.
* Visit /add_verse to add a verse, and then visit /utils/update_popular_verses to load popular verses.

Note: If you are having trouble registering a new user while on your local machine, try commenting out the code for sending the activation emails in the user_observer model.