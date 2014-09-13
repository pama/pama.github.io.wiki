
`This is a basic how to for test and dev environments, use this configuration in production at your own risk.`


## Sources

* http://beginrescueend.com/rvm/install/
* https://github.com/ascarter/nginx-ubuntu-rvm


## Document content

* Bootstrap
   * System update
   * Manage users
*  Basic configuration
   * Default languages
   * Timezone
   * Security auto updates
   * Make the environment more comfortable
* RVM installation
* Install passenger and nginx
* Install mySql
* Install Postgresql


## Bootstrap

Note: Tested with Ubuntu 12.04 LTS.


### System update

```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
```

### Manage users

As a good practice, we will block ssh access to root user, create a new user with root access and create an user for running rails applications.

Add a new 'rails' user for getting the rails applications:

```
$ sudo addgroup rails && sudo adduser --ingroup rails rails
```

New sudoer user must belong to admin group. We may need to create admin group:

```
$ addgroup --system admin
```

Create the new user and add it to the admin group:

```
$ sudo addgroup your_user && sudo adduser --ingroup your_user your_user
$ usermod -a -G admin your_user
```

Edit sudoers and add admin:

```
$ sudo visudo
## Allows people in group admin to run all commands
%admin  ALL=(ALL) ALL
```

Disable root and allow only your_user to login system via SSH (Authentication section):

```
$ vim /etc/ssh/sshd_config
AllowUsers your_user another_user
PermitRootLogin no
X11Forwarding no
```

Reload configuration:

```
$ service ssh reload
```

Verify user

```console
$ su your_user
$ sudo -s -H your_user
```

### Basic configuration


#### Default languages

Add default language pack to avoid LANG errors: 

```
$ cat <<"EOF" > /var/lib/locales/supported.d/en
en_US ISO-8859-1
en_US.UTF-8 UTF-8
en_US.ISO-8859-15 ISO-8859-15
EOF

$ cat <<"EOF" > /var/lib/locales/supported.d/pt
pt_PT.UTF-8 UTF-8
pt_PT.UTF-8@euro UTF-8
pt_PT ISO-8859-1
pt_PT@euro ISO-8859-15
EOF
```

Reconfigure locales:

```
$ sudo dpkg-reconfigure locales
```

**NOTE:** If for some reason you get problems like:

```
perl: warning: Falling back to the standard locale ("C").
locale: Cannot set LC_CTYPE to default locale: No such file or directory
locale: Cannot set LC_ALL to default locale: No such file or directory
```

Edit .bashrc host file:

```
$ vim /home/rails/.bashrc
```

And add the following lines:

```
export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

#### Timezone (usually you don't need to do this procedure)

Configure timezone:

```
$ dpkg-reconfigure tzdata
Geographic area: Europe
Time zone: Lisbon
```

Add pt Time Server:

```
$ vim /etc/ntp.conf
server pt.pool.ntp.org
```

Apply changes to time server:

```
$ /etc/init.d/ntp start
```

#### Security auto updates (usually you don't need to do this procedure)
  
Enable auto installation of security updates:

```
$ apt-get -y install unattended-upgrades
```

Use crontab:

```
$ cat <<EOF>> /etc/cron.weekly/apt-security-updates
echo "**************" >> /var/log/apt-security-updates
date >> /var/log/apt-security-updates
aptitude update >> /var/log/apt-security-updates
aptitude safe-upgrade -o Aptitude::Delete-Unused=false --assume-yes --target-release `lsb_release -cs`-security >> /var/log/apt-security-updates
echo "Security updates (if any) installed"
EOF

$ chmod +x /etc/cron.weekly/apt-security-updates
```

APT Security Updates Log Rotation:

```
$ cat <<EOF>> /etc/logrotate.d/apt-security-updates
/var/log/apt-security-updates {
        rotate 2
        weekly
        size 250k
        compress
        notifempty
}
EOF
```

#### Make the environment more confortable

```
$ cat<<"EOF">>~/.inputrc
"\e[A": history-search-backward
"\e[B": history-search-forward
EOF

$ cat<<"EOF">~/.vimrc
syntax on
set background=dark
set esckeys
set ruler
set laststatus=2
set nobackup

" Usefull setting for working with Ruby files.
autocmd BufNewFile,BufRead *.rb set tabstop=2 shiftwidth=2 smarttab expandtab softtabstop=2 autoindent
autocmd BufNewFile,BufRead *.rb set smartindent cinwords=if,elsif,else,for,while,try,rescue,ensure,def,class,module

" Usefull setting for working with Python files.
autocmd BufNewFile,BufRead *.py set tabstop=4 shiftwidth=4 smarttab expandtab softtabstop=4 autoindent
" Automatically indent a line that starts with the following words (after we press ENTER).
autocmd BufNewFile,BufRead *.py set smartindent cinwords=if,elif,else,for,while,try,except,finally,def,class
EOF
```

### RVM installation

We will install RVM as a user in rails account:

```
$ sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core \
zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 libxml2-dev \
libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison libcurl4-openssl-dev
$ curl -L get.rvm.io | bash -s stable
$ echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm" # Load RVM function' >> ~/.bash_profile
$ source ~/.bash_profile`
$ su -l rails
$ rvm install ruby ree
$ rvm --default use ree
```

If you want to autoload the bashrc:

```
$ vim ~/.bash_profile
```

And add at the end of file:

```
source ~/.bashrc
```

### Install passenger and nginx

Install passenger and accept ngnix installation in default path (/opt/nginx):

```
gem install passenger
rvmsudo passenger-install-nginx-module
```

Create init.d startup script for a Passenger install of nginx

```
sudo wget --no-check-certificate http://github.com/ascarter/nginx-ubuntu-rvm/raw/master/nginx -O /etc/init.d/nginx
sudo chmod +x /etc/init.d/nginx
```

Now you can use one of the following commands:

```
$ sudo /etc/init.d/nginx stop
$ sudo /etc/init.d/nginx start
$ sudo /etc/init.d/nginx restart
```

### Install mySql

Install mysql server:

```
$ sudo apt-get install mysql-server
```

We also need dev libs for rails compilation:

```
$ sudo apt-get install libncurses5-dev zlib1g-dev libmysqlclient15-dev
```

### Install Postgresql

Install Postgresql server:

```
$ sudo apt-get install postgresql
```

We also need dev libs for rails compilation:

```
$ sudo apt-get install libpq-dev
```

Setup a postgresql password:

```
$ sudo -u postgres psql postgres
```

And type '\password postgres':

```
psql (9.1.11)
Type "help" for help.

postgres=# \password postgres
Enter new password: 
Enter it again: 
postgres-# \quit
```

Edit

```
$ sudo vim /etc/postgresql/9.1/main/postgresql.conf
```

And uncomment the following line:

```
# listen_addresses = 'localhost'
```