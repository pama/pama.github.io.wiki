**NOTE:** This document is a working draft.

Ruby Windows community does an outstanding work to provide better tools for Windows users. However, in my personal experience sooner or later you will find yourself struggling with gems that don't work as expected. Moreover, ruby performance is an evident issue in Windows.

This tutorial describes my Microsoft Windows development setup through Ubuntu server virtualization.

## Document content

* VPS
   * Installation preparation
   * Create a new VPS
   * Ubuntu installation
   * Network configuration
*  Create rails environment
   * Add static IP
   * Basic configuration    
       * Make the environment more comfortable.
   * RVM installation
   * Install passenger and nginx
   * Install mySql

## VPS

### Installation preparation

Download Oracle [VirtualBox](https://www.virtualbox.org/) and [Ubuntu Server](http://releases.ubuntu.com/). In this tutorial I will use Precise Pangolin, server version. 

**Note:** If you decide to go for a newer version, take in account that may be harder to find a solution for upcoming problems. I recommend you to use LTS versions.

### Create a new VPS

**TODO:**
* describe how to create a new VPS in virtual box.

Run Oracle VirtualBox. In Oracle VM VirtualBox Manager:

* Click in the ubuntu-server virtual machine.
* Click in the settings icon (toolbar).
* In the settings dialog, select 'Storage'.
* In storage options, Locate the 'Storage Tree', expand the 'IDE Controller' and select 'Empty'.

choose-a-virtual-cd-disk.png

* In 'CD/DVD Drive', click in the disk item e select the 'Choose a virtual CD/DVD disk file ...'. Add the Ubuntu image you have downloaded.

choose-a-virtual-dc-disk-file.png

* Click in ok.
* In 'Oracle VirtualBox Manager' select the new VPS entry and press start to launch the virtual machine and start the operational system installation.

### Ubuntu installation

The installation is straightforward. You can accept the majority of default values but you need to install OpenSSH Server. You will have that option in installation wizard.

### Network Configuration



## Create rails environment

### Network Configuration

For accessing Ubuntu with SSH and, at the same time, have access to internet we need to configure the VPS to use a Bridge connection.

If the VPS is running, stop it and in 'Oracle VirtualBox Manager' select the new VPS entry and click in 'Settings' icon. Then select 'Network'. In 'Adapter 1' select 'Bridged Adapter' in 'Network Adapter'.

In VPS console, edit interfaces to define a static IP:

```
$ sudo vim /etc/network/interfaces
```

And replace 'iface eth0 inet dhcp' line with:

```
# iface eth0 inet dhcp
iface eth0 inet static
        address 192.168.1.3
        netmask 255.255.255.0
        gateway 192.168.1.1
```

Address and gateway may be different in your netowork configuration (use 'ipconfig' console command to get your gateway). Save the file and reload:

```
$ sudo ifdown eth0
$ sudo ifup eth0
```

Ping a website to see if you can reach it. I recommend a reboot, sometimes after the first reboot you loose connection to the Internet.

If you can't ping a website you may need adjustments in local DNS servers. Try to ping google dns servers:


```
$ ping 8.8.8.8
```

If you get a reply you will need to add google dns servers to interfaces file. If you can't ping google dns server you may have a problem that is not in the scope of this documentation.

```
$ sudo vim /etc/network/interfaces
```

And add 'dns-nameservers' to the 'iface' configuration:

```
iface eth0 inet static
        address 192.168.1.3
        netmask 255.255.255.0
        gateway 192.168.1.1
        dns-nameservers 8.8.8.8 8.8.4.4
```

Try again to ping a website. If working as expected you can connect through SSH, which is much easier than using VirtualBox console.


### Basic configuration

Update ubuntu

```
$ sudo apt-get update
$ sudo apt-get dist-upgrade
```

Add default pt-PT language pack to avoid LANG errors: 

```
$ sudo cat <<"EOF" > /var/lib/locales/supported.d/pt
pt_PT.UTF-8 UTF-8
pt_PT.UTF-8@euro UTF-8
pt_PT ISO-8859-1
pt_PT@euro ISO-8859-15
EOF
```

Make the environment more comfortable:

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
$ source ~/.bash_profile
$ rvm install ruby 1.9.3
$ rvm --default use 1.9.3
```

### Install passenger and nginx

In some circumstances may be useful to use virtual hosts (for instance, if you don't want to start webrick or you want to easily use host file with your rails projects).

Install passenger and accept ngnix installation in default path (/opt/nginx):

```
gem install passenger
rvmsudo passenger-install-nginx-module
```

Create init.d scripts for controlling nginx state.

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

**TODO**: 

* add virtual host configuration
* add to %SystemRoot%\system32\drivers\etc\hosts




### Install mySql

Install mysql server with dev libs for rails compilation:

```
$ sudo apt-get install mysql-server libncurses5-dev zlib1g-dev libmysqlclient15-dev
```