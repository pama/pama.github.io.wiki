## Sources

* http://beginrescueend.com/rvm/install/
* http://wiki.brightbox.co.uk/docs:rvm
* http://blog.brightbox.co.uk/posts/nginx-passenger-3-ubuntu-packages


## Document content

* Install RVM as user
* Remove Apache
* Install brightbox ngnix and passenger
* Update monit

TODO:
* Add more basic verification: timezone, default languages, make the system more confortable for remote ssh, etc. 

## Instalation

### System update

```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
```

### Rvm installation

**NB:** This will install RVM as a user (in default rails account)

```
$ sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core \
zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 libxml2-dev \
libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison
$ curl -L get.rvm.io | bash -s stable
$ echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile
$ source ~/.bash_profile
$ rvm install ruby 1.9.2
$ rvm --default use 1.9.2
```

### Remove apache from system

stop apache:

```
$ sudo monit stop apache
```

Prevent Apache from starting up on the next boot:

```
$ sudo update-rc.d -f apache2 remove
```

Remove apache from system:

```
$ sudo apt-get remove apache2
```

Delete the Apache monitoring config file:

```
$ sudo rm /etc/monit/conf.d/apache.monitrc
```

### Nginx and passenger installation

We should install Brightbox ngnix since is more recent than lucid version.

Add Brightbox repository to sources.list:

```
$ sudo vim  /etc/apt/sources.list
```

Add at the end the following line:

```
deb http://apt.brightbox.net/ lucid passenger-nginx
```

Save it and update apt-get:

```
$ sudo apt-get update
```

Install the nginx + passenger:

```
$ sudo apt-get install nginx-full
$ sudo -s -H
$ cat <<EOF > /etc/nginx/conf.d/passenger.conf
passenger_root /usr/lib/phusion-passenger;
EOF
$ cat <<EOF > /etc/nginx/conf.d/rvm.conf
passenger_ruby /home/rails/.rvm/wrappers/ruby-1.9.2-p318/ruby;
EOF
$ exit
```

Create a new config file for monitoring Nginx in /etc/monit/conf.d/nginx.monitrc:

```
check process nginx with pidfile /var/run/nginx.pid
  start program = "/etc/init.d/nginx start"
  stop program  = "/etc/init.d/nginx stop"
  group server
```

Finally we need to resart monit:

```
sudo /etc/init.d/monit restart
```

### Munin installation

**TODO**