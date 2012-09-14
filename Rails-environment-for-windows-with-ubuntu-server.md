**NOTE:** This document is a working draft.

Ruby Windows community does an outstanding work to provide better tools for Windows users. However, in my personal experience sooner or later you will find yourself struggling with gems that don't work as expected. Moreover, ruby performance is an evident issue in Windows.

This tutorial describes my development setup base in Ubuntu server virtualization.

## Document content

* VPS
   * Installation preparation
   * Create a new VPS
   * Ubuntu installation
   * Network configuration
*  Create rails environment
   * Basic configuration    
       * Make the environment more comfortable.
   * RVM installation
   * Install passenger and nginx
   * Install mySql

## VPS

### Installation preparation

Download Oracle [VirtualBox](https://www.virtualbox.org/) and [Ubuntu Server](http://releases.ubuntu.com/). In this tutorial I will use Precise Pangolin, server version. 

**Note:** If you decide to go for a newer version, take in account that may be harder to find a solution for upcoming problems. I recommend you to use LTS version.

### Create a new VPS

**TODO:** describe a VPS preparation.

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

If the VPS is running, stop it and in 'Oracle VirtualBox Manager' select the new VPS entry and click in 'Settings' icon. Then select 'Network' and in 'Adapter 1' select 'Bridged Adapter' in 'Network Adapter'.

You can now start the VPS to configure Rails environment.