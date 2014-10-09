# References

* [Advanced Active Record in Rails 4](http://www.informit.com/articles/article.aspx?p=2220311&seqNum=13)

# When a key is nil

Say you have:

```ruby
class CreateUsers < ActiveRecord::Migration
  def change
    enable_extension "hstore"

    create_table :users do |t|
      t.string :name
      t.hstore :members

      t.timestamps
    end
  end
end
```

And the model:

```ruby
class User < ActiveRecord::Base
  store_accessor :members, :uncles, :cousins
end
```

And you seed it with:

```ruby
u = User.new
u.name = 'Maria'
u.members = { uncles: '10', cousins: nil }
u.save

u = User.new
u.name = 'Oliver'
u.members = { uncles: '12' }
u.save
```

In the console you get:

```
#<User id: 3, name: "Maria", members: {"uncles"=>"10", "cousins"=>nil}, created_at: "2014-10-09 13:26:30", updated_at: "2014-10-09 13:26:30">

#<User id: 4, name: "Oliver", members: {"uncles"=>"12"}, created_at: "2014-10-09 13:26:30", updated_at: "2014-10-09 13:26:30">
```

If you seek for nil you can't because the query will convert it to NULL instead:

```
> User.where("members -> :key = :value", key: 'cousins', value: nil).count
SELECT COUNT(*) FROM "users"  WHERE (members -> 'cousins' = NULL)
=> 0
```

However, if you don't add the key, then it will work:

```
> User.where("not members ? :key", key: 'cousins').first
SELECT  "users".* FROM "users"  WHERE (not members ? 'cousins')  ORDER BY "users"."id" ASC LIMIT 1
=> #<User id: 4, name: "Oliver", members: {"uncles"=>"12"}, created_at: "2014-10-09 13:26:30", updated_at: "2014-10-09 13:26:30">
```