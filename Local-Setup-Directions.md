Below are directions for setting up Memverse on a local machine. If you use Windows, the easiest way to do this is probably to install VMware Player (there are free and paid versions) or Oracle's VirtualBox. Using one of these virtualization software or something like them, you can setup a virtual Linux computer. For information on how to setup Ubuntu (virtual or otherwise) to work with rails development, please see this useful article: [[http://ryanbigg.com/2010/12/ubuntu-ruby-rvm-rails-and-you/]]. (Note: The blog post does not seem to mention that a MySQL client must also be installed - Josiah used "mysql-client-5.1" on Ubuntu.)

# First, clone the repository using:
git clone git@github.com:avitus/Memverse.git
# Run 'bundle install'
# Create a MySQL database called 'memverse_development' on your local machine.
mysqladmin -u root -p create memverse_development
After creating DB but before running migrations:
# Create a database.yml file with the following:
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
# mysql -u root -p[password] memverse_development < iso_country_list.sql
# mysql -u root -p[password] memverse_development < iso_us_states.sql
# mysql -u root -p[password] memverse_development < memverse_quests.sql
# rake db:migrate
# rake bloggity:bootstrap_db
# rake bloggity:bootstrap_bloggity_assets
# Setup the chat channel per directions on this page: [[Setting up chat channel]]
# Visit /admin/get_last_verse_data to populate the FinalVerse table

Note: If you are having trouble registering a new user while on your local machine, try commenting out the code for sending the activation emails in the user_observer model.