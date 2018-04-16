Create a workspace with Ruby on rails.

# Install Postgresql 10

Stope the built in server, in case it's running:

```
$ sudo service postgresql stop
```

Remove the server from the machine:

```
$ sudo apt-get --purge remove postgresql\*
```

To add the Postgresql repository, open:

```
$ sudo vim /etc/apt/sources.list.d/pgdg.list
```

And add:

```
deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
```

Run:

```
$ wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```

Finally, to install the new Postgresql version:

```
$ sudo apt-get update
$ sudo apt-get install postgresql-10
```

To give aditional permissions to postgres user, open:

```
$ sudo vim /etc/postgresql/10/main/pg_hba.conf
```

locate:

```
local   all             postgres                                peer
```

And replace `peer` by `trust`. Save. Start the server:

```
$ sudo service postgresql start
```

Create a ubuntu user:

```
$ sudo -u postgres createuser ubuntu
```

To make sure that it's working, try to access to the postgres terminal:

```
$ psql -U postgres
```

Now we just need to create a superuser for using with rails:

```
postgres=# CREATE USER luis with password 'luis' SUPERUSER;
```

And give him permissions to create dbs:

```
postgres=# ALTER USER luis CREATEDB;
```

Press enter and type `\q` to exist.