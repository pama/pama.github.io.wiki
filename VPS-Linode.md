This tutorial assumes that 'Ubuntu 14.04 LTS' Linode distribution is being used.

## Document content

* VPS basic setup
* Installation of Nginx + Phusion passenger through official Phusion Passenger APT repository
* RVM Installation to setup ruby 2.2
* Configure Ngnix to host a domain
* First deploy with capistrano (TODO)

## VPS basic setup

In this tutorial I'm assuming that the VPS has the public IP 45.56.64.204. To get your VPS IP, go to 'Remote Access' section available in 'Linode Manager'. You should replace all the IPs addresses in this tutorial with your own.

For basic configuration you need to access to your VPS as a root user. Open your terminal, and type:

```
$ ssh root@ip
```

to open a new ssh session. Ip should be replaced by the VPS ip. .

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

### Time Zone

