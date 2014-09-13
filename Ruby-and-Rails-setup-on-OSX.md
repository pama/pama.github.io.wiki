My basic setup is based on:

* [Homebrew](http://brew.sh)
* [rbenv](https://github.com/sstephenson/rbenv)

I recommend you to read the documentation before following this receipt as the current procedure may change or your particular scenario may require small adjustments.

## Setup

### Install Apple command-line tools

Install Apple command-line tools from [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). Don't forget to launch Xcode to complete the installation.

### Install Homebrew

Open the terminal and type:

```console
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

And verify the installation (you should see a message like 'Your system is ready to brew'):

```console
$ brew doctor
```

In case you want to replace the Mac built-ins tools, add homebrew/dupe:

```console
$ brew tap homebrew/dupes
```

And install all the packages needed for Ruby development:

```console
$ brew install apple-gcc42 autoconf pkg-config git
```

### Install rbenv




