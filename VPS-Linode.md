This document will guide you through a Linode virtual private server configuration, allowing you to deploy your Rails projects. By the end of this tutorial you will have:

* Ruby 2.2 and Rails 4.2 managed by RVM
* Nginx web server running rails applications with Passenger Phusion
* Postgresql

## Index

* [VPS setup](VPS-Linode#vps-setup)
  * [Hostname](VPS-Linode#hostname)
  * [Time zone](VPS-Linode#time-zone)
  * [Default language pack](VPS-Linode#default-language-pack)
  * [Update](VPS-Linode#update)
  * [Create a new user to host the rails apps](VPS-Linode#create-a-new-user-to-host-the-rails-apps)
  * [TODO: Making the ssh environment comfortable](VPS-Linode#making-the-ssh-environment-comfortable)
* [RVM and Ruby 2.2 installation](VPS-Linode#rvm-and-ruby-22-installation)
* [Nginx with Phusion Passenger installation](VPS-Linode#nginx-with-phusion-passenger-installation)
* [Create a test rails application](VPS-Linode#create-a-test-rails-application)
  * [Gemset](VPS-Linode#gemset)
  * [Rails 4.2](VPS-Linode#rails-42)
  * [New rails app and environment variables](VPS-Linode#new-rails-app-and-environment-variables)
  * [nginx.conf]((VPS-Linode#nginxconf)
* Setup capistrano and deploy (TODO)

The current tutorial assumes that 'Ubuntu 14.04 LTS' Linode distribution is being used and that the VPS public IP is 45.56.64.204. You will need to replace all addresses in the examples with your VPS IP.

## VPS setup

Open your terminal and type:

```
$ ssh root@45.56.64.204
```

to access to your VPS as a root user.

### Hostname

I like to use Greek mythologic figures for my hostnames. For the current example I've chosen 'acheron', the river of pain:

```
$ echo "acheron" > /etc/hostname
$ hostname -F /etc/hostname
```

hostname command should return the selected hostname:

```
$ hostname
acheron
```

Open '/etc/hosts'. I like to use vim for that:

```
$ vim /etc/hosts
```

And you should see something similar to:

```
127.0.0.1       localhost
127.0.1.1       ubuntu

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

After 127.0.1.1, type your VPS IP, press tab, and type your VPS hostname:


```
127.0.0.1       localhost
127.0.1.1       ubuntu
45.56.64.204    acheron

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

### Time zone

In the terminal, type:

```
$ dpkg-reconfigure tzdata
```

And choose your location.

### Default language pack

Edit .bashrc host file:

```
$ vim /root/.bashrc
```

And add the following lines:

```
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

Save and quit. Reload .bashrc

```
$ source /root/.bashrc
```

Add a default language pack to avoid LANG errors: 

```
$ cat <<"EOF" > /var/lib/locales/supported.d/en
en_US ISO-8859-1
en_US.UTF-8 UTF-8
en_US.ISO-8859-15 ISO-8859-15
EOF
```

And reconfigure locales:

```
$ dpkg-reconfigure locales
```

### Update

```
$ apt-get update
$ apt-get upgrade
```

### Create a new user to host the rails apps

To create a 'rails' user with root access:

```
$ adduser rails
$ usermod -a -G sudo rails
```

logout and reconnect with the new user:

```
$ logout
$ ssh rails@45.56.64.204
```

### Making the ssh environment comfortable

TODO

## RVM and Ruby 2.2 installation

Type:

```
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable
```

After installing run:

```
$ source /home/rails/.rvm/scripts/rvm
$ type rvm | head -n 1
```

And you should see:

```
rvm is a function
```

To install Ruby 2.2 type:

```
$ rvm install 2.2
$ rvm use --default 2.2 
```

## Nginx with Phusion Passenger installation

type:

```
$ sudo apt-get install libcurl4-openssl-dev
$ gem install passenger
$ rvmsudo passenger-install-nginx-module
``` 

Accept the defaults and when asked, choose 'Yes: download, compile and install Nginx for me'. Now you need to create a init.d startup script for nginx:

```
sudo wget --no-check-certificate http://github.com/ascarter/nginx-ubuntu-rvm/raw/master/nginx -O /etc/init.d/nginx
sudo chmod +x /etc/init.d/nginx
```

For starting nginx, you should use one of the following commands:

```
$ sudo service nginx stop
$ sudo service nginx start
$ sudo service nginx restart
```

you can do the same with:

```
$ sudo /etc/init.d/nginx stop
$ sudo /etc/init.d/nginx start
$ sudo /etc/init.d/nginx restart
```

Finally, we need to set the ngninx service to run at startup:

```
$ sudo update-rc.d nginx defaults
```

## Create a test rails application

Because we are setting up a production environment, we don't want to install gem docs:

```
$ echo gem: --no-document >> ~/.gemrc
```

### Gemset 

To create a test rails application I recommend you to create a compartmentalized independent ruby setup, where ruby, gems and irb will be separated and self-contained from the system, and from other self-contained setups. In this example, you will create a 'test' gemset:

```
$ rvm gemset create test
```

Load the gemset

### Rails 4.2

Load the gemset and install rails:

```
$ rvm gemset use test
$ gem install rails -v 4.2
```

**NB:** you should create a gemset for each project you will deploy

Create a directory to hold your new rails application:

```
$ mkdir ~/webapps
```

Create a new Rails app:

```
$ rails new ~/webapps/my_test
$ cd ~/webapps/my_test
```

And create a rvm project inside `~/webapps/my_test` directory:
 
```
$ rvm --ruby-version use 2.2@test
```

You need to create a controller with an action and set it as root at `config/routes.rb`:

```
$ rails g controller dashboard index
```

Edit `config/routes.rb`and add the following route:

```ruby
root 'dashboard#index'
```

Inspecting 'config/secrets.yml'

```
$ cat config/secrets.yml
```

We realize that in production environment, at the the end of the file rails is expecting SECRET_KEY_BASE environment variable:

```
production:
  secret_key_base: <%= ENV["SECRET_KEY_BASE"] %>
```

You need to setup SECRET_KEY_BASE. Generate a secret key:

```
$ RAILS_ENV=production rake secret
```

Open `/etc/profile`

```
$ sudo vim /etc/profile
```

And set the environment variable with the result of the `rake secret` command:

```
export SECRET_KEY_BASE=GENERATED_CODE
```

Save and type and reload `/etc/profile`:

```
$ source /etc/profile
```

Verify it with:

```
$ env | grep SECRET_KEY_BASE
```

And you should see the secret key you have inserted.

### nginx.conf

Finally we need to configure nginx.conf to load our test rails app.

```
$ sudo vim /opt/nginx/conf/nginx.conf
```

locate the following text inside server section:

```
location / {
    root   html;
    index  index.html index.htm;
}
```

Comment it an add the following lines:

```
location / {
    # root   html;
    # index  index.html index.htm;

    root /home/rails/webapps/my_test/public;
    passenger_enabled on;
    passenger_ruby /home/rails/.rvm/gems/ruby-2.2@test/wrappers/ruby;
}
```

Save and exit. Restart the server:

```
$ sudo service nginx restart
```

Go to your browser and type the IP address of your VPS:

```
http://45.56.64.204/
```

And you should see dashboard#index being rendered in your browser.

## TODO

* Install Postgresql
* Install munin and monit
* Install a mail server
* Deploy the application in our own domain
* Deploy using capistrano