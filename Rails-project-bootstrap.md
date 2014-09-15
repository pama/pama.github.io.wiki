## Index

* [Prerequisites](Rails-project-bootstrap#prerequisites)
* [Create a new Rails project](Rails-project-bootstrap#create-a-new-rails-project)
* [Add RSpec](Rails-project-bootstrap#rspec)
* [Add Haml](Rails-project-bootstrap#haml)
* [Add Boostrap](Rails-project-bootstrap#add-bootstrap)
* [Add form](Rails-project-bootstrap#add-form)
* [Heoroku basic config](Rails-project-bootstrap#heroku-basic-config)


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

**Note**: From now on I will omit git commits, but you should do it often. For more information read Git section at [Rails Learning Resources](Rails-Learning-Resources)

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

Open `config/application.rb` and add:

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

## Haml

Open Gemfile and add:

```
gem 'haml-rails', '~> 0.5.3'
```

And run bundle install. At this time I usually create a dashboard controller:

```console
$ rails g controller dashboard index --no-helper --no-assets --no-controller-specs --no-view-specs
```

You also need to replace `application.html.erb` with haml version:

```console
$ git mv app/views/layouts/application.html.erb app/views/layouts/application.html.haml 
```

Open the file and replace its content with a Haml version, you can use a Haml to Html converter like [html2haml](http://html2haml.heroku.com).

**NOTE**: instead using `--no-helper --no-assets --no-controller-specs --no-view-specs`, you can do it permanently in `config/application.rb` like:

```ruby
config.generators.stylesheets = false
config.generators.javascripts = false
config.generators.helper = false
# ...
```
 
## Add Boostrap

Open your Gemfile and add:

```
gem 'bootstrap-sass', '~> 3.2.0'
gem 'autoprefixer-rails'
```

Run bundle install and remove `app/assets/stylesheets/application.css`:

```console
$ bundle install
$ git rm app/assets/stylesheets/application.css
```

Create a new `app/assets/stylesheets/application.css.scss` file. Open it and add:

```scss
@import 'bootstrap-sprockets';
@import 'bootstrap';
```

Open `app/assets/javascripts/application.js` and add (after requiring query):

```
//= require bootstrap-sprockets
```

Run the dev server, open the website in the browser and inspect the Html with 'view source' option.

## Add form

Open Gemfile and add:

```
gem 'bootstrap_form', '~> 2.1.1'
`
``

And run bundle install. Afterwards, open `application.css.scss` and add:

```scss
@import 'rails_bootstrap_forms';
```

## Heoroku basic config

TODO