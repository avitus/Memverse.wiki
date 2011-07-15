Once you have setup Memverse on your local machine and have ssh access to a sub-domain of memverse.com, you can deploy with Capistrano. Make sure that the capistrano and capistrano-ext gems are setup locally. You may need to unpack version 1.2.1 of the gem from the vendor/gems folder.

1. Edit the config/deploy.rb to include a new stage in the set :stages settings.

2. In the config/deploy folder add a new .rb file with a filename the same as the stage you have setup. So if you added a stage called dev3 in step 1, you will need to create a file in config/deploy called dev3.rb. You can use the existing files as guidelines for setting up yours.

3. You will need to setup your remote server to use the latest version of RubyGems. We will have more information on this soon.

4. Run "cap [insert stage name here: e.g., dev3] deploy:setup" to setup the environment to work with capistrano

5. Add a database.yml file with proper settings to shared/config folder.

6. Run "cap [insert stage name here: e.g., dev3] deploy:cold" to deploy your application for the first time. In the future, you will omit the ":cold" part. If you run into any issues with Capistrano that says it failed running a command which including bundle install, try getting an ssh command line to your current directory and run "bundle install --deployment". This has solved the issue for us several times.

7. Run the following commands from your current directory:

   a. mysql -u [username] -p[password] memverse_development < iso_country_list.sql

   b. mysql -u [username] -p[password] memverse_development < iso_us_states.sql

   c. mysql -u [username] -p[password] memverse_development < memverse_quests.sql

8. While the local setup directions tell you how to rake the database properly, we have found that this sometimes fails on the server and prefer to use rake db:schema:load, which seems to work better.

9. Setup the chat channel per directions on this page: [[Setting up chat channel]]

10. Visit /admin/get_last_verse_data to populate the FinalVerse table.

This article is a work in progress. More information coming soon.