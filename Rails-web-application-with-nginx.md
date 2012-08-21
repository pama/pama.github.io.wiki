## Requisites

* [VPS Basic configuration] (beta-vps)


## Document content

* Configure virtual hosting
* Create mysql database
* Create capistrano deploy script

## Configure virtual hosting

We will create a rails application for beta2.metodinheiro.pt domain.

As a rails user, create a directory root for beta2.metodinheiro.pt

```
$ mkdir /home/rails/sites/md
$ mkdir /home/rails/sites/md/public
```

Add rvmrc

```
$ cd /home/rails/sites/md
$ rvm --rvmrc --create ree@beta2.metododinheiro
```

Add an entry to nginx.conf:

```
$ sudo vim /opt/nginx/conf/nginx.conf
server {
    listen 80;
    server_name beta2.metododinheiro.pt;
    root /home/rails/sites/md/current/public;   # <--- be sure to point to 'public'!
    passenger_enabled on;
}
```

Note: If you get the *'could not build the server_names_hash, you should increase server_names_hash_bucket_size: 32'* error you need to add 'server_names_hash_bucket_size' directive to http section.

and restart nginx:

```
$ sudo /etc/init.d/nginx restart
```

## Running a Standalone Passenger application with a non-standard Ruby version

In this example, «/home/rails/sites/md2» is used as the directory of the application that requires a Ruby version different from the global passenger_ruby (which is, for the sake of example, 1.9.2).

This section assumes you have the «passenger» gem already installed in the @global gemset of your chosen Ruby version.

First of all, a new rvmrc file needs to be generated. If there's already one for an older version of Ruby, feel free to rename or delete it.

```
$ cd /home/rails/sites/md2
$ ls -a | grep rvmrc
.rvmrc
$ mv .rvmrc .rvmrc.old
$ rvm --rvmrc --create use 1.9.2@beta2.md2-radiant
```

Then, you need to modify the Nginx config accordingly to reflect that the main Nginx server will need to act as a reverse proxy to the backend Passenger Standalone.

You will probably need to edit the «server» section describing your application such as the one in the previous section of this article, to look like the following. You can choose any socket name, as far it matches in all of your configs. I chose a name here based on the application's gemset, which, in turn, describes the actual environment of the app.

```
upstream md2_radiant_upstream {
    server unix:/tmp/md2-radiant.socket;
}

server {
    listen 80;
    server_name radiant.beta2.metododinheiro.pt;
    root /home/rails/sites/md2/public;   # <--- be sure to point to 'public'!
    location / {
        proxy_pass http://md2_radiant_upstream;
        proxy_set_header Host $host;
    }
}
```

So far so good, after a configuration reload the main Nginx server will reverse proxy requests to radiant.beta2.metododinheiro.pt to the socket specified in the upstream record.

Now, before the reload, we need to make sure the socket actually exists and there's a Standalone Passenger watching it.

```
$ cd /home/rails/sites/md2
$ passenger start --socket /tmp/md2-radiant.socket --user rails -e production --nginx-version 1.2.3 --pid-file /home/rails/sites/md2/tmp/pids/passenger.pid -d
```

It's best to be verbose when starting Passenger Standalone — it can get confused fairly easily.

Once Passenger has started and detached itself from your current shell, you can visit (e. g.) radiant.beta2.metododinheiro.pt and check how well it works after migrating to another Ruby version.

In case Passenger doesn't want to start normally, you might want to omit the «-d» (for «daemonize» or «detach») option from the earlier command line to see the output or check the logs.

**NOTE:** The «touch tmp/restart.txt» trick won't work with Passenger standalone. You'll need either to reload it manually or handle this in your deployment scenario (e. g. tell Capistrano to do the following).

```
$ passenger stop --pid-file /home/rails/sites/md2/tmp/pids/passenger.pid
$ passenger start --socket /tmp/md2-radiant.socket --user rails -e production --nginx-version 1.2.3 --pid-file /home/rails/sites/md2/tmp/pids/passenger.pid -d
```

The PID file needs to be specified manually due to Passenger Standalone's habit of naming the PID files after the port it runs on. If there's no port to run on (as we're serving through a UNIX domain socket), it usually gets confused if you don't specify which PID file is its own.

## Create mysql database

Run mysql console:

```
$ mysql -u root -p
```

And create a utf-8 database:

```
CREATE DATABASE md DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL PRIVILEGES ON *.* TO 'md_usr'@'localhost' IDENTIFIED BY 'Dug7Ov5od]' WITH GRANT OPTION;
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON md.* TO 'md_usr'@'localhost' IDENTIFIED BY 'Dug7Ov5od]';
```

Exit mysql console.

## Create capistrano deploy script

#### In your local machine

If necessary, install capistrano gem:

```
$ gem install capistrano
```

Capify the project:

```
$ capify .
```

Edit the deploy.rb file and add the following script:

```ruby
set :application, "md"
set :domain, "beta2.metododinheiro.pt"
set :repository,  "git@codebasehq.com:mdmanagement/md/md.git"
set :use_sudo, false
set :deploy_to, "/home/rails/sites/#{application}"
set :user, 'rails'
set :ssh_options, { :forward_agent => true }

# Or: `accurev`, `bzr`, `cvs`, `darcs`, `git`, `mercurial`, `perforce`, `subversion` or `none`
set :scm, :git
set :branch, 'master'

role :web, domain                          # Your HTTP server, Apache/etc
role :app, domain                          # This may be the same as your `Web` server
role :db,  domain, :primary => true # This is where Rails migrations will run
# role :db,  "your slave db-server here"

# if you want to clean up old releases on each deploy uncomment this:
after "deploy:restart", "deploy:cleanup"
after 'deploy:update_code', 'deploy:symlink_shared'
after 'deploy', 'deploy:migrate'

require "bundler/capistrano"

set :rvm_ruby_string, 'ree@beta2.mdpoker'                     # Or:
require "rvm/capistrano"                               # Load RVM's capistrano plugin.

# If you are using Passenger mod_rails uncomment this:
namespace :deploy do
  task :start do ; end
  task :stop do ; end

  desc "Tell Passenger to restart the app."
  task :restart, :roles => :app, :except => { :no_release => true } do
    run "#{try_sudo} touch #{File.join(current_path,'tmp','restart.txt')}"
  end

  desc "Symlink shared configs and folders on each release."
  task :symlink_shared do
    run "ln -nfs #{shared_path}/config/database.yml #{release_path}/config/database.yml"
    run "ln -nfs #{shared_path}/system #{release_path}/public/system"
  end
end
```

Run ssh Agent

```
$ eval `ssh-agent`
$ ssh-add -t 1h
```

Setup capistrano

```
$ cap deploy:setup
```

At production server, create a shared database.yml file:

```
$ su -l rails
$ mkdir /home/rails/sites/md/shared/config
$ cat <<EOF>> /home/rails/sites/md/shared/config/database.yml
production:
  adapter: mysql
  encoding: utf8
  database: md
  host: localhost
  pool: 5
  username: md_usr
  password: Dug7Ov5od]
EOF
$ vim /home/rails/sites/md/shared/config/database.yml
```

In your local development environment deploy the application:

```
$ cap deploy
```