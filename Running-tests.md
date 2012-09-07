Note: it is a good idea to run bundle exec rake db:test:prepare occasionally.

- 'bundle exec cucumber features' to run Cucumber tests (if you're doing this headless then you will need to use 'xvfb-run' in front of that command -- for example, Ubuntu Server would fail the @javascript tagged tests unless you can use xvfb-run)
- 'bundle exec cucumber features/badges/earn_consistency_badge.feature --require features' to run a single feature
- 'rake jasmine' to launch Jasmine server on port 8888, then go to http://localhost:8888 to run the tests. Jasmine checks JavaScript code.
- 'bundle exec rspec' to run unit tests