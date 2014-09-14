## Index

* [Prerequisites](rails-project-bootstrap/#prerequisites)
* [Create a new Rails project](rails-project-bootstrap/#create-a-new-rails-project)
* [Add RSpec](rails-project-bootstrap/#rspec)
* [Add Boostrap](rails-project-bootstrap/#add-bootstrap)
* [Add form](rails-project-bootstrap/#add-form)


## Prerequisites

* [Ruby and Rails setup on OSX](Ruby-and-Rails-setup-on-OSX)

## Create a new Rails project

To create a new rails project without minitest:

```console
$ rails new chess-pt -T
```

Create a git repository:

```console
$ git init chess-pt
$ cd chess-pt
```

Edit .gitignore and add:

```
# OSX
.DS_Store

# Rubymine
.idea

# vim
tags
*.swp
```

Add and commit:

```terminal
$ git add .
$ git commit -m "Initial commit."
```

## Add RSpec

Edit Gemfile and add:

```gemfile
group:development,:test do
  gem 'rspec-rails', '~> 3.1.0'
  gem 'factory_girl_rails', '~> 4.4.1'
end

group:test do
  gem "faker", "~> 1.4.3"
  gem "capybara", "~> 2.4.1"
  gem "database_cleaner", "~> 1.3.0"
  gem "launchy", "~> 2.4.2"
  gem "selenium-webdriver", "~> 2.43.0"
end
```

And run bundle install:

```console
$ bundle install
```

Create the databases and install rspec:

```console
$ rake db:create:all
$ rails generate rspec:install
```

Open .rspec and add:

```
--format documentation
```

Open config/application.rb and add:

```ruby
config.generators do|g|
  g.test_framework :rspec,
    fixtures: true,
    view_specs: false,
    helper_specs: false,
    routing_specs: false,
    controller_specs: true,
    request_specs: false
  g.fixture_replacement :factory_girl, dir: 'spec/factories'
end
```

Don't forget that every time you run db:migrate you should clone the database:

```console
$ rake db:test:clone
```

And test RSpec:

```console
$ bundle exec spec
```

## Add Boostrap
## Add form

