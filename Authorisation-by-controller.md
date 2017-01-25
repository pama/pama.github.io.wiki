Assuming that our app has a Company role where the payed customers have access to a private zone, and an Admin role to manage all the platform, we can scope our routes to match company and admin roles:

```ruby
namespace :admin do
  root to: 'dashboard#index'

  resources :users
  # ...
end

namespace :company do
  root to: 'dashboard#index'

  # ...
end

root to: 'home#index'
``` 

That will allow us to access to our controllers prefixed by /company/ or /admin/ (eg: localhost:3000/admin/users).

At controller level, we need to restrict the user access:

```ruby
class ApplicationController < ActionController::Base
end

class ApplicationSignedInController < ApplicationController
  before_action :required_login

  private
    def not_allowed
      redirect_to dashboard_path
    end

    def dashboard_path
      if current_user.admin?
        admin_root_path
      else
        company_root_path
      end
    end
end

class CompanyApplicationController < ApplicationSignedInController
  before_action :redirect_if_not_allowed

  def redirect_if_not_allowed
    unless current_user.company?
      not_allowed
    end
  end
end

class AdminApplicationController < ApplicationSignedInController
  before_action :redirect_if_not_allowed

  def redirect_if_not_allowed
    unless current_user.admin?
      not_allowed
    end
  end
end
```

Know we need to inherit from the right controller:

```ruby
# app/controllers/company/users_controller.rb
class Company::UsersController < CompanyApplicationController
  def index
    # ...
  end
end
```
