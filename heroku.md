Summary:

* [Deploy](heroku#deploy)
* [Database](heroku#database)



## Deploy

to deploy a given branch (add -f for forcing):

```
$ git push pama v1:master
```

to compile assets:

```
$ heroku run rake assets:precompile --app <application name>
```

## Database

to clean the database:

```
$ heroku pg:reset DATABASE --app <application name>
```

then we just need to migrate and seed:

```
$ heroku run rake db:migrate --app <application name>
$ heroku run rake db:seed --app <application name>
```

or combine the last two with:

```
$ heroku run rake db:setup --app <application name>
```

## Manage multiple heroku accounts:

* https://github.com/ddollar/heroku-accounts

```
$ heroku accounts
$ heroku accounts:set work
```