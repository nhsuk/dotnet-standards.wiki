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
Start the virtual machine that you have just created. You will be asked to select a startup disk. Choose the Ubuntu iso image that you downloaded earlier. Ubuntu will now install itself onto the virtual machine. Make sure you choose the **Install Ubuntu ** option. Choose other options as appropriate.
## Fix screen resize issues
Now that Ubuntu is installed, you'll need to fix the screen resizing issue. 
In a terminal window, within your virtual machine, run the following command:
`sudo apt install dkms build-essential linux-headers-generic`
From the VirtualBox _Devices_ menu select _Install Guest Additions CD image_ . Click _Run_ when asked if you'd like to run it. Enter the password that you created when you installed Ubuntu. When the software has completed installing restart the virtual machine. Screen resizing should now work correctly.


# Set up a development environment
All of the setup for the development environment should be carried out within the virtual machine that you have created using the above steps.
## Install Wagtail
Wagtail is a django based cms
In a terminal window use the following command to install Wagtail
`pip install wagtail`
## Install Postgres
Postgres is a SQL database
In a terminal window use the following command to install postgres
`sudo apt install postgresql libpq-dev postgresql-client postgresql-client-common`
## Install psycopg2
psycopg2 is a postgres SQL database adapter for python
In a terminal window use the following command to install pyscopg2
`pip install psycopg2`
## Install pgAdmin
pgAdmin is a web based UI for postgres
Follow the instructions [here](https://www.pgadmin.org/download/pgadmin-4-apt/) to install pgAdmin
## Install Visual Studio Code
Visual Studio Code is an integrated development environment.
In a terminal window use the following command to install Visual Studio Code
`sudo snap install --classic code`
# Getting a copy of the code base
You'll need to get access to the nhsuk git repository on azure
Browse to the nhsuk git repository [here](https://dev.azure.com/nhsuk). Your logon credentials will be <firstname>.<lastname>@nhschoices.net. If you don't know the password to your nhschoices email address, contact NHS Website Service Desk at nhswebsite.servicedesk@nhs.net or 0300 303 5444.
Once you can log into the nhsuk git repository if you are setup as a Stakeholder, then you will need to be added as a Basic User - contact Keith Moyo on Slack, he will be able to do this for you.



