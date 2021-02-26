This page gives detail on how to set up a development environment for Wagtail CMS.
# Introduction
This page gives details of how to set up a development environment for Wagtail CMS. This page details just one way of getting a development environment set up, but there are other options. the Other options section at the end of this page will give some details about other options which are available. This guide assumes that you are starting with a PC or laptop running Windows 10.

# Set up a virtual machine
First you'll need to install and set up a virtual machine on which to run your development environment.
## Install VirtualBox
You need to install software on which to run your virtual machine - VirtualBox. You can download VirtualBox [here](https://www.virtualbox.org/) . It is recommended that the minimum version that you install is 6 (versions prior to 6 are more likely to encounter problems with hyper-v). 
## Download an Ubuntu iso image
You can download an Ubuntu iso image [here.](https://ubuntu.com/download/desktop)  It is recommended that you down the latest LTS (Long Term Support) image (at time of writing this is Ubuntu 20.04.2.0 LTS).
## Create a virtual machine in VirtualBox
Start VirtualBox, from the Machine menu select New. Give the VM a name, choose a Machine Folder, select Linux as Type and select Ubuntu 64-bit as version, click Next. Give the VM as much memory as you can, move the slider to the right, close to the end of the green bar, click Next. Choose Create a virtual hard disk now, click Create. Choose VDI (VirtualBox Disk Image), click Next. Choose Fixed size, click Next. Choose a disk size of 20GB. If you don't have sufficient disk space for this then choose the largest disk size that you can. Click Create. Your virtual machine will now be created.
## Install the operating system
Start the virtual machine that you have just created. You will be asked to select a startup disk. Choose the Ubuntu iso image that you downloaded earlier. Ubuntu will now install itself onto the virtual machine.