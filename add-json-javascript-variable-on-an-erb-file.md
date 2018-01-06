Lets imagine we have a set of users and we want to send back that lisk though a ajax request when we click on a link:

![](https://d.pr/free/i/Zp76ui+)

We need to bind a click event to "json example" link:



``` erb
<%= link_to 'Json example', '#', id: 'link_example' %>

<script type="text/javascript">
  $( document ).on('turbolinks:load', function() {
    
    // binds click event to the link with test id
    $('#link_example').click(function(event) {
      
      // we don't want to follow the link, but execute the bind code
      event.preventDefault();
      
      // creates a users javascript variable
      var users = <%= @users.to_json.html_safe %>;
      
      // submits the ajax request sending the users through values. that
      // will be available on rails side though params[:values]
      $.ajax({
        method: 'get',
        dataType: 'json',
        url: '<%= users_path %>',
        data: { values: users }
      });
    });
  });
</script>
```

The trick is on .html_safe, that will generate valid JavaScript on the returned HTML:

``` html
// creates a users javascript variable
var users = [{"id":1,"name":"Paulo","age":90,"created_at":"2018-01-06T17:33:24.816Z","updated_at":"2018-01-06T17:33:24.816Z"},{"id":2,"name":"John","age":0,"created_at":"2018-01-06T17:33:34.324Z","updated_at":"2018-01-06T17:33:34.324Z"}];
```

If we don't use it, rails will make the json string html safe, and the result will be invalid in javascript point of view:

``` html
// creates a users javascript variable
var users = [{&quot;id&quot;:1,&quot;name&quot;:&quot;Paulo&quot;,&quot;age&quot;:90,&quot;created_at&quot;:&quot;2018-01-06T17:33:24.816Z&quot;,&quot;updated_at&quot;:&quot;2018-01-06T17:33:24.816Z&quot;},{&quot;id&quot;:2,&quot;name&quot;:&quot;John&quot;,&quot;age&quot;:0,&quot;created_at&quot;:&quot;2018-01-06T17:33:34.324Z&quot;,&quot;updated_at&quot;:&quot;2018-01-06T17:33:34.324Z&quot;}];
```

After clicking on the link, we can see our users list present in the params:

```
Started GET "/users?id=12&values%5B0%5D%5Bid%5D=1&values%5B0%5D%5Bname%5D=Paulo&values%5B0%5D%5Bage%5D=90&values%5B0%5D%5Bcreated_at%5D=2018-01-06T17%3A33%3A24.816Z&values%5B0%5D%5Bupdated_at%5D=2018-01-06T17%3A33%3A24.816Z&values%5B1%5D%5Bid%5D=2&values%5B1%5D%5Bname%5D=John&values%5B1%5D%5Bage%5D=0&values%5B1%5D%5Bcreated_at%5D=2018-01-06T17%3A33%3A34.324Z&values%5B1%5D%5Bupdated_at%5D=2018-01-06T17%3A33%3A34.324Z" for 127.0.0.1 at 2018-01-06 17:47:34 +0000
Processing by UsersController#index as JSON
  Parameters: {"id"=>"12", "values"=>{"0"=>{"id"=>"1", "name"=>"Paulo", "age"=>"90", "created_at"=>"2018-01-06T17:33:24.816Z", "updated_at"=>"2018-01-06T17:33:24.816Z"}, "1"=>{"id"=>"2", "name"=>"John", "age"=>"0", "created_at"=>"2018-01-06T17:33:34.324Z", "updated_at"=>"2018-01-06T17:33:34.324Z"}}}
```