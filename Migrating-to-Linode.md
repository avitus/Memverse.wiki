Steps to Migrate from Dreamhost to Linode

0. Drop existing database

    > bundle exec rake db:drop RAILS_ENV=production

1. Create new DB on Linode

    > mysqladmin -u root -p create memverse_production

    mysql> GRANT ALL PRIVILEGES ON memverse_production.* TO 'avitus';

    mysql> exit;

    > mysql -p -h localhost memverse_production < memverse_production_11-20-2011.sql

2. Migrate database

    > bundle exec rake db:migrate RAILS_ENV=production

3. Create admin users
