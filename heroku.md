Summary:

* [Deploy](heroku#deploy)
* [Database](heroku#database)
* [Environment](heroku#environment)
* [Dump](heroku#dump-and-download-a-dump-file)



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

## Dump and download a dump file

```
$ heroku pgbackups:capture --app <application name>
$ curl -o latest.dump `heroku pgbackups:url --app <application name>`
```

To see the backup list

```
$ heroku pgbackups --app <application name>
```

move the file to a public area, such as Public at dropbox

```
$ heroku pgbackups:restore DATABASE 'https://dl.dropboxusercontent.com/u/10707952/latest.dump' --app <application name> --confirm <application name>
```

## Environment

to get the current environment:

```
heroku config --app <application name>
```

to change the environment:

```
$ heroku config:add RACK_ENV=staging RAILS_ENV=staging --app <application name>
```

## Manage multiple heroku accounts:

* https://github.com/ddollar/heroku-accounts

```
$ heroku accounts
$ heroku accounts:set work
```