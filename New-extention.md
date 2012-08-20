For creating a new md-faq extension type in you radiant project root:

```
$ ./script/generate extension md-faq
```

Radiant generator will create for you the following files in 'vendor/extensions':

```
vendor/extensions/md_faq/app/controllers
vendor/extensions/md_faq/app/helpers
vendor/extensions/md_faq/app/models
vendor/extensions/md_faq/app/views
vendor/extensions/md_faq/config/locales
vendor/extensions/md_faq/config/initializers
vendor/extensions/md_faq/db/migrate
vendor/extensions/md_faq/lib/tasks
vendor/extensions/md_faq/README.md
vendor/extensions/md_faq/md_faq_extension.rb
vendor/extensions/md_faq/lib/tasks/md_faq_extension_tasks.rake
vendor/extensions/md_faq/config/locales/en.yml
vendor/extensions/md_faq/config/routes.rb
vendor/extensions/md_faq/config/initializers/radiant_config.rb
vendor/extensions/md_faq/lib/radiant-md_faq-extension.rb
vendor/extensions/md_faq/radiant-md_faq-extension.gemspec
vendor/extensions/md_faq/spec/controllers
vendor/extensions/md_faq/spec/models
vendor/extensions/md_faq/spec/views
vendor/extensions/md_faq/spec/helpers
vendor/extensions/md_faq/features/support
vendor/extensions/md_faq/features/step_definitions/admin
vendor/extensions/md_faq/Rakefile
vendor/extensions/md_faq/spec/spec_helper.rb
vendor/extensions/md_faq/spec/spec.opts
vendor/extensions/md_faq/cucumber.yml
vendor/extensions/md_faq/features/support/env.rb
vendor/extensions/md_faq/features/support/paths.rb
```