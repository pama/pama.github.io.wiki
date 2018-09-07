Model:

``` ruby
class Company < ApplicationRecord
  has_many :offers
end

class Offer < ApplicationRecord
  belongs_to :company
end
```

Seed

``` ruby
c1 = Company.create!(name: 'whatever 1')
c2 = Company.create!(name: 'whatever 2')
Offer.create(company: c1, name: 'offer 1')
Offer.create(company: c2, name: 'offer 2')
Offer.create(company: c1, name: 'offer 3')
Offer.create(company: c2, name: 'offer 4')
Offer.create(company: c1, name: 'offer 5')
Offer.create(company: c2, name: 'offer 6')
```

Controller

``` ruby
class HomeController < CompanyController
  def index
    # ....
  end
end
```

View:

```erb
<h1>Offers</h1>
<h4><%= @company.name %></h4>

<p>You have 10 active offers and 0 expired offers</p>

<table class="table">
  <thead>
    <tr>
      <th>Title</th>
      <th>Published at</th>
      <th>Company Name</th>
    </tr>
  </thead>

  <tbody>
    <% @offers.each do |offer| %>
      <tr>
        <td><%= offer.name %></td>
        <td><%= offer.created_at %></td>
        <td><%= offer.company.name %></td>
      </tr>
    <% end %>
  </tbody>
</table>
```

## Example 1

``` ruby
class HomeController < ApplicationController
  def index
    @company = Company.first
    @offers = @company.offers.order(:created_at)
  end
end
```

view:

![](https://d.pr/i/yvt9nQ+)

Log, first hit

```
Started GET "/" for ::1 at 2018-09-07 13:39:42 +0100
   (0.2ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
Processing by HomeController#index as HTML
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.3ms)  SELECT "offers".* FROM "offers" WHERE "offers"."company_id" = ? ORDER BY "offers"."created_at" ASC  [["company_id", 1]]
  Rendered home/index.html.erb within layouts/application (9.7ms)
Completed 200 OK in 259ms (Views: 205.7ms | ActiveRecord: 1.7ms)
```

Log, 2nd hit

```

Started GET "/" for ::1 at 2018-09-07 13:39:43 +0100
Processing by HomeController#index as HTML
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.2ms)  SELECT "offers".* FROM "offers" WHERE "offers"."company_id" = ? ORDER BY "offers"."created_at" ASC  [["company_id", 1]]
  Rendered home/index.html.erb within layouts/application (1.5ms)
Completed 200 OK in 22ms (Views: 17.8ms | ActiveRecord: 0.6ms)
```


## Example 2

``` ruby
class HomeController < ApplicationController
  def index
    @company = Company.first
    @offers = Offer.all.order(:created_at)
  end
end
```

View

![](https://d.pr/i/dCFsaC+)

Log, first hit

```
Started GET "/" for ::1 at 2018-09-07 13:36:28 +0100
   (0.6ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
Processing by HomeController#index as HTML
  Company Load (0.4ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.5ms)  SELECT "offers".* FROM "offers" ORDER BY "offers"."created_at" ASC
  Company Load (0.2ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.2ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Rendered home/index.html.erb within layouts/application (29.5ms)
Completed 200 OK in 273ms (Views: 243.1ms | ActiveRecord: 2.7ms)
```

Log, second hit

```
Started GET "/" for ::1 at 2018-09-07 13:36:43 +0100
Processing by HomeController#index as HTML
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.2ms)  SELECT "offers".* FROM "offers" ORDER BY "offers"."created_at" ASC
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Rendered home/index.html.erb within layouts/application (5.6ms)
Completed 200 OK in 24ms (Views: 19.9ms | ActiveRecord: 0.8ms)
```

## Example 3

controller:

```ruby
class HomeController < ApplicationController
  def index
    @company = Company.first
    @offers = Offer.all.order(:created_at)
  end
end
```

View:

``` erb
<table class="table">
  <thead>
    <tr>
      <th>Title</th>
      <th>Published at</th>
      <th>Company</th>
      <th>
    </tr>
  </thead>

  <tbody>
    <% @offers.each do |offer| %>
      <tr>
        <td><%= offer.name %></td>
        <td><%= offer.created_at %></td>
        <td><%= offer.company.name %></td>
        <td><%= @company.name %>
      </tr>
    <% end %>
  </tbody>
</table>
```

View:

![](https://d.pr/i/gKrEQQ)

Log, first hit

```
Started GET "/" for ::1 at 2018-09-07 14:04:44 +0100
   (0.1ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
Processing by HomeController#index as HTML
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.5ms)  SELECT "offers".* FROM "offers" ORDER BY "offers"."created_at" ASC
  Company Load (0.2ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Rendered home/index.html.erb within layouts/application (28.3ms)
Completed 200 OK in 283ms (Views: 258.1ms | ActiveRecord: 2.6ms)
```

Log, second hit

```
Started GET "/" for ::1 at 2018-09-07 14:04:48 +0100
Processing by HomeController#index as HTML
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" ORDER BY "companies"."id" ASC LIMIT ?  [["LIMIT", 1]]
  Rendering home/index.html.erb within layouts/application
  Offer Load (0.2ms)  SELECT "offers".* FROM "offers" ORDER BY "offers"."created_at" ASC
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  Company Load (0.1ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
  CACHE Company Load (0.0ms)  SELECT  "companies".* FROM "companies" WHERE "companies"."id" = ? LIMIT ?  [["id", 2], ["LIMIT", 1]]
  Rendered home/index.html.erb within layouts/application (4.9ms)
Completed 200 OK in 26ms (Views: 21.4ms | ActiveRecord: 0.8ms)
```

## Discussion

On the first example I was expecting to see a CACHE Load like we see in the second example, or at least see a Company Load for each record.

Is also interesting to note that in the first example, only one query happens for the company id 1, whereas in the second and third example, we see two hits.

![](https://d.pr/i/wooamF+)
![](https://d.pr/i/4gZevC+)