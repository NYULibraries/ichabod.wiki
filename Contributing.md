So you want to contribute code to NYU's Hydra instance? Awesome!
We encourage the following for getting enhancements/fixed incorporated into Hydra-NYU.

1. Browse the source
2. Report bugs on GitHub Issues
3. Fork the repo and submit a pull request on GitHub, bonus points for increasing the testing coverage

## Code Style
We want our code to conform to a particular style so that developers can easily understand, review,
and work with/on each other's code.  We follow this [Ruby Style Guide](https://github.com/bbatsov/ruby-style-guide).

## Testing
[We](https://coveralls.io/r/NYULibraries/ichabod)
[love](https://coveralls.io/r/NYULibraries/nyulibraries-assets)
[tests](https://coveralls.io/r/NYULibraries/authpds-nyu).
[Seriously](https://coveralls.io/r/NYULibraries/nyulibraries-deploy).
Please make sure you have tests to accompany your code changes.
A pull request with just a failing test is lovely.  
A pull request with just code changes and no tests is whatever the opposite of lovely is.
Tests are in [`spec`](/NYULibraries/ichabod/blob/master/spec) and [`features`](/NYULibraries/ichabod/blob/master/features).
For testing frameworks, we use the [RSpec](http://rspec.info) and [Cucumber](http://cukes.info).
For deterministic HTTP testing we use [VCR](/vcr/vcr).

## Environments
Just a development environment currently. Not anywhere near production ready.

## Deploy
We use Jenkins and Capistrano to deploy our code, so once your pull request has been merged, the changes will be
pushed automatically to the appropriate environment. For quick deployment we have a set of [shared deployment scripts](https://github.com/NYULibraries/nyulibraries-deploy).

### UI
This being a rails application, UI components are in [`app/views`](/NYULibraries/hydra-nyu/blob/master/app/views)
and [`app/assets`](/NYULibraries/hydra-nyu/blob/master/app/assets).  At the NYU Division of Libraries we have a
[shared set of layouts and assets](/NYULibraries/nyulibraries-assets) that we leverage across applications so
you may want to start there.

Keep in mind we use [Twitter's Bootstrap](http://twitter.github.io/bootstrap/) front-end framework to, well, bootstrap
our UI.

### Searching
We use [Hydra](https://github.com/projecthydra/hydra) which in turn uses [Blacklight](https://github.com/projectblacklight/blacklight)
functionality for searching Solr. Blacklight allows for complete overrides of controllers and helper functions, so the best way to change or customize search functionality is by familiarizing yourself with the original Blacklight function and tweak from there.

### Login
We use a custom extension of [Authlogic](/binarylogic/authlogic) for [PDS](/scotdalton/authpds) at [NYU](/scotdalton/authpds-nyu).
