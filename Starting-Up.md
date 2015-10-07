Things you will need
* Ruby 1.9.3 or higher (RVM or rbenv recommended)
* Git
* GitHub account
* Java
* Bundler gem (gem install bundler)
* MySQL

First we clone the repo
``` sh
$ git clone git@github.com:NYULibraries/ichabod.git
```
Then we switch directory to our repo
``` sh
$ cd ichabod
```
Then install all gem dependencies
``` sh
$ bundle install
```
Then we get a jetty instance generated
``` sh
$ bundle exec rails g hydra:jetty
```
Then we migrate our databases
``` sh
$ bundle exec rake db:migrate RAILS_ENV=development
```
Start up the jetty server (Fedora and solr!)
``` sh
$ bundle exec rake jetty:start
```
After waiting for a few seconds, (for Jetty) run
``` sh
$ bundle exec rake ichabod:load['spatial_data_repository','./ingest/sdr.xml']
$ bundle exec rake ichabod:load['lib_guides','./ingest/libguides.xml']
```
Progress on a load can be tracked using:
```
tail -f log/development.log
```
Finally get rails server running
``` sh
$ bundle exec rails server
```