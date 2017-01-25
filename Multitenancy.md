## Introduction

> a tenant is a group of users who share a common access with specific privileges to the software instance, in [multitenancy](https://en.wikipedia.org/wiki/Multitenancy)

There are a few [multitenancy gems](https://www.ruby-toolbox.com/categories/Multitenancy), but how about if you want to do your own code?

In this discussion, the tenant will be represented by an *account*, and the system will identify the tenant through the subdomain request. An *account* has one *member*, representing the account owner, and has multiple *projects*, used to demonstrate how to scope by the current tenant.

## Setup

Create a migration file:

```
$ rails g migration initial_model
```

and add:

``` ruby
class InitialModel < ActiveRecord::Migration[5.0]
  def change
    create_table :members do |t|
      t.string :email,              null: false, default: ""
  
      # ...    
      t.timestamps null: false
    end
  
    create_table :accounts do |t|
      t.integer :owner_id
      t.string :subdomain
    
      t.timestamps null: false
    end
  
    create_table :projects do |t|
      t.string :name
      t.references :account
    
      t.timestamps null: false
    end
  end
end
```

for each table, create a model:

``` ruby
# app/model/member.rb
class Member < ApplicationRecord
  has_many :subscribers
end

# app/model/account.rb
class Account < ApplicationRecord
  belongs_to :owner, class: Member
end

# app/model/project.rb
class Project < ApplicationRecord
  belongs_to :account
end
```

## Scoping by Account

The main goal is to ensure that members only see their own data:

```
# gets all the projects that belongs to the current tenant
current_account.projects

# create a user for a particular tenant
current_account.projects.create(...)
```

Open `app/controllers/application_controller.rb` and add:

``` ruby
class ApplicationController < ActionController::Base
  def current_account
    @account ||= Account.find_by(subdomain: request.subdomain)
  end
  helper_method :current_account # makes it available on your views
  
  private
    # before filter that makes sure that no one can access to a controller
    # if a tenant is not present 
    def require_account!
      redirect_to dashboard_path unless current_account
    end
end
```

All controllers inherit from ApplicationController, and we can access to our tenant through `current_account` method.

```ruby
class ProjectsController
  before_action :require_account!

  def index
    @projects = current_account.projects
  end
end
```

