**NOTE:** This document is a working draft.

Ruby Windows community does an outstanding work to provide better tools for windows users. However, in my personal experience sooner or later you will find yourself struggling with gems that don't work as expected. Moreover, ruby performance is an evident problem in Windows.

This tutorial will describe my development setup base in Ubuntu server virtualization.

## Tools installation

Download Oracle [VirtualBox](https://www.virtualbox.org/) and [Ubuntu Server](http://releases.ubuntu.com/). In this tutorial I will use Lucid Lynx, an older LTS version, because it's harder to search for solutions when I get problems in the latest Ubuntu versions. 

### Create a new VPS

In Oracle VM VirtualBox Manager:

1. Click in the ubuntu-server virtual machine.
2. Click in the settings icon (toolbar).
3. In the settings dialog, select 'Storage'.
4. In storage options, Locate the 'Storage Tree', expand the 'IDE Controller' and select 'Empty'.

choose-a-virtual-cd-disk.png

5. In 'CD/DVD Drive', click in the disk item e select the 'Choose a virtual CD/DVD disk file ...'. Add the ubuntu image you have downloaded.

choose-a-virtual-dc-disk-file.png

6. Click in ok.
7. In 'Oracle VirtualBox Manager' presse start to launch the virtual machine and start the operational system installation.