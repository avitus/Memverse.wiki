Note: it is a good idea to run bundle exec rake db:test:prepare occasionally.

## Integration Tests

Ensure that you have redis running locally: 

`redis-server &`

Then run Cucumber tests with:

`bundle exec cucumber features `

To run Cucumber tests headless (in order for @javascript tests to pass)

`xvfb-run bundle exec cucumber features`

To run tests for a single feature:

`bundle exec cucumber features/badges/earn_consistency_badge.feature --require features`

## Javascript Tests

launch Jasmine server on port 8888, then go to http://localhost:8888 to run the tests. 

`rake jasmine `

## Unit Tests

`bundle exec rspec`

or

`bundle exec rspec spec/models/memverse_spec.rb` to run a single spec