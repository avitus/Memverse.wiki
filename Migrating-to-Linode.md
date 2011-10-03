Steps to Migrate from Dreamhost to Linode

1. Create new DB on Linode

    mysqladmin -u root -p create memverse_production
    > GRANT ALL PRIVILEGES ON memverse_production.* TO 'avitus';
    > exit;
    mysql -p -h localhost memverse_production < memverse_production_10-03-2011.sql



