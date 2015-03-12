This tutorial assumes that 'Ubuntu 14.04 LTS' Linode distribution is being used.

## Document content

* VPS basic setup
* Installation of Nginx + Phusion passenger through official Phusion Passenger APT repository
* RVM Installation to setup ruby 2.2
* Configure Ngnix to host a domain
* First deploy with capistrano (TODO)

## VPS basic setup

For basic configuration you need to access to your VPS as a root user. Open your terminal, and type:

```
$ ssh root@ip
```

Where ip should be replaced by the VPS ip. You can get it in 'Remote Access' tab available in 'Linode Manager'.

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

