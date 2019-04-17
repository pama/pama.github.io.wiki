My basic setup is based in:

* [Homebrew](http://brew.sh)
* [rbenv](https://github.com/sstephenson/rbenv) or [RVM](http://rvm.io/)

I recommend you to read Hmebrew and rbenv documentation as this How To may be outdated.

## Index

* [Setup](Ruby-and-Rails-setup-on-OSX#setup)
* [Install Ruby and Rails with RVM](Ruby-and-Rails-setup-on-OSX#install-with-rvm)
* [Install Ruby and Rails with Rbenv](Ruby-and-Rails-setup-on-OSX#install-with-rbenv)
* [References](Ruby-and-Rails-setup-on-OSX#references)

## Setup

### Install Apple command-line tools

Install Apple command-line tools from [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). Don't forget to launch Xcode to complete the installation. Open the terminal and type:

```console
$ xcode-select --install
```

### Install Homebrew

To install Howebrew type:

```console
$ /usr/bin/ruby -e "$(curl -fsSL
  https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

And verify the installation (you should see a message like 'Your system is ready to brew'):

```console
$ brew doctor
```

#### Replace the Mac built-ins tools

I usually skip this section, but in case you want to replace the Mac built-ins tools, add homebrew/dupe:

```console
$ brew tap homebrew/dupes
```

And install all the packages needed for Ruby development:

```console
$ brew install apple-gcc42 autoconf pkg-config git
```

## Install Ruby and Rails with rvm

```
$ \curl -sSL https://get.rvm.io | bash -s stable
```

```
$ source /Users/pama/.rvm/scripts/rvm
```

```
$ rvm reinstall 2.1.2 --disable-binary
```

### Create 
## Install Ruby and Rails with rbenv

### Install rbenv

Rbenv can be installed cloning its repository to ~/.rbenv hidden directory. I prefer to use brew:

```console
$ brew install rbenv ruby-build
```

You should look at caveats. Because I prefer to use ~/.rbenv, I usually ignore RBENV_ROOT setup. To enable shims and autocompletion, open bash_profile and add:

```
if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi
```

Close your terminal and reopen it.

### Install Ruby

```console
$ rbenv install 2.5.3
$ rbenv install 2.6.1
```

After installing a new ruby version you should run the rehash command:

```console
$ rbenv rehash
```

To set a default type:

```console
$ rbenv global 2.6.1
```

Test it:

```console
$ ruby -v
```

If you don't want to install rdoc and/or ri when installing gems type:

```console
$ echo gem: --no-document >> ~/.gemrc
```

Install bundler and rubygems-bundler:

```console
$ gem install bundler rubygems-bundler
```

And enable rubygems-bundler so that you never have to use `$ bundle exec ...`:

```console
$ gem regenerate_binstubs
```

And finally, add bundler and rubygems-bundler to all versions of Ruby that you might install with rbenv:

```console
$ echo bundler >> ~/.rbenv/default-gems
$ echo rubygems-bundler >> ~/.rbenv/default-gems
```

**Note**: When installing rbenv through brew, you may need to create ~/.rbenv before applying the previous command:

```console
$ mkdir ~/.rbenv
```

### Install Rails

```console
$ gem install rails
$ rbenv rehash
```

## References

* [Rails OS X Developer Guide: Installing an rbenv-based Rails stack on Mavericks and Mountain Lion](http://blog.55minutes.com/2013/09/rails-os-x-install-guide/)
* [rbenv: A Simple, New Ruby Version Management Tool](http://www.rubyinside.com/rbenv-a-simple-new-ruby-version-management-tool-5302.html)