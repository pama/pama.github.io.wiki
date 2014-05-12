Add the following code inside Gemfile:

```ruby
group :development, :test do
  gem "rspec-rails", "~> 2.14.0"
  gem "factory_girl_rails", "~> 4.2.1"
end

group :test do
  gem "faker", "~> 1.1.2"
  gem "capybara", "~> 2.1.0"
  gem "database_cleaner", "~> 1.0.1"
  gem "launchy", "~> 2.3.0"
  gem "selenium-webdriver", "~> 2.39.0"
end
```

And run bundle install. Make sure you create a test database:

```
$ bundle exec rake db:create:all
```

Install RSpec:

```
$ bundle exec rails generate rspec:install
```

Open .rspec and add:

```
--format documentation
```

Open config/application.rb and add:

```ruby
config.generators do |g|
  g.test_framework :rspec,
  fixtures: true,
  view_specs: false,
  helper_specs: false,
  routing_specs: false,
  controller_specs: true,
  request_specs: false
  g.fixture_replacement :factory_girl, dir: "spec/factories"
end
```

Clone database:

```
$ rake db:test:clone
```

**NB**: you should do this command every time you do rake db:migrate

To run your specs do:

```
$ bundle exec rspec
```