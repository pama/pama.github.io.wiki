In this document I describe my common setup for rails applications.

## Unit tests

In GEMFILE add:

```ruby
group :development, :test do 
  gem "rspec-rails", "~> 2.10.1" 
  gem "factory_girl_rails", "~> 3.2.0" 
  gem "guard-rspec", "~> 0.7.0" 
end 

group :test do 
  gem "faker", "~> 1.0.1" 
  gem "capybara", "~> 1.1.2" 
  gem "database_cleaner", "~> 0.7.2" 
  gem "launchy", "~> 2.1.0" 
end
```

Run bundler

```bash
$ bundle install
```

Create all databases

```bash
$ bundle exec rake db:create:all
```

Initialise RSpec

```bash
$ rails g rspec:install
```

Open .rspec and add the following line:

```yaml
--format documentation
```

Opne config/application.rb and add:

```ruby
config.generators do |g|
  g.test_framework :rspec,
    fixtures: true,
    view_specs: false,
    helper_specs: false,
    routing_specs: false,
    controller_specs: true,
    request_specs: true
  g.fixture_replacement :factory_girl, dir: "spec/factories"
end
```

## Twitter bootstrap

Add to GEMFILE:

```ruby
# twitter bootstrap
gem "therubyracer"
gem "less-rails" #Sprockets (what Rails 3.1 uses for its asset pipeline) supports LESS
gem "twitter-bootstrap-rails"
```

Run bundle:

```bash
$ bundle install
```

Install it:

```bash
$ rails g bootstrap:install
```

And generate a new layout:

```bash
$ rails g bootstrap:layout application fixed
```

Open bootstrap_and_overrides.css and add:

```css
.sidebar-nav { margin-top: 20px; }
```

## Simple forms

Add to GEMFILE:

```ruby
gem 'simple_form'
```

And run bundle:

```bash
$ bundle install
```

Run the generator:

```bash
$ rails generate simple_form:install --bootstrap
```