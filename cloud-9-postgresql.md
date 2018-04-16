Create a workspace with Ruby on rails.

# Install Postgresql 10

Stop the built-in server, in case it's running:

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

And replace `peer` by `trust`. and add the following line:

```
local   all             luis                                md5
```

Save. Start the server:

```
$ sudo service postgresql start
```

Create a ubuntu user:

```
$ sudo -u postgres createuser ubuntu
```

To make sure that it's working, try to access the postgres terminal:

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

# Configure GitHub

To generate an SSH key, type the following command:

```
$ ssh-keygen -t rsa -b 4096 -C "your@email.com"
```

Replace your@email.com with your email address. Accept all the defaults and set a password. The type:

```
$ cat ~/.ssh/id_rsa.pub
```

Copy the file content and add it to Github.

# JamNet setup

Step down from workspace:

```
$ cd ..
```

And rename the directory:

```
$ mv workspace workspace-original
```

Clone the repoistory:

```
$ git clone git@github.com:calderJamNet/Jamnet-v3.git workspace
```

Go to the directory:

```
$ cd workspace
```

And install Ruby 2.4.3 and set it as the default version:

```
$ rvm install 2.4.3
$ rvm --default 2.4.3
```

Copy the sample database file:

```
$ cp config/database.postgresql.yml config/database.yml
```

Open the `config/database.yml` file and replace the username with `luis` and uncomment the password and add `luis`. Create the database:

```
$ rails db:create
```

Download the file with audio:

```
$ wget https://www.dropbox.com/s/s3ullen611tihsi/pama.zip?dl=0
```

Rename the file and unzip it to ``

```
$ mv pama.zip\?dl\=0 pama.zip
$ unzip pama.zip -d db/seeds/pama
```

Copy the .env file to the project root. (not provided for security reasons) and bundle:

```
$ bundle
```

Then rebuild the database:

```
$ rails db:drop db:create db:migrate db:seed
```