1) Add `gem 'geocoder', :path => 'local/dir/path'` to Gemfile
_Note that I also had to add `gem 'test-unit'` since it is required for >= ruby 2.1.0_
2) run 
```
bundle exec rake db:adaptor
bundle exec rake db:create
bundle exec rake db:migrate
```
to create the database
3) run `bundle exec rake test:units` to run the unit tests and `bundle exec rake test` to run them all
