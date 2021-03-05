This page gives details of how to set up a development environment for Wagtail CMS.
# Introduction
This page details just one way of getting a development environment set up, but there are other options. The Other options section at the end of this page will give some details about other options which are available. This guide assumes that you are starting with a PC or laptop running Windows 10.

# Set up a virtual machine
First you'll need to install and set up a virtual machine on which to run your development environment.
## Install VirtualBox
You need to install software on which to run your virtual machine - VirtualBox. You can download VirtualBox [here](https://www.virtualbox.org/) . It is recommended that the minimum version that you install is 6 (versions prior to 6 are more likely to encounter problems with hyper-v). 

## Create a virtual machine in VirtualBox
1. Start VirtualBox.
1. Machine menu select New. 
1. Give the VM a name, choose a Machine Folder, select Linux as Type and select Ubuntu 64-bit as version, click Next. 
1. Give the VM as much memory as you can, move the slider to the right, close to the end of the green bar, click Next. 
1. Choose Create a virtual hard disk now, click Create. 
1. Choose VDI (VirtualBox Disk Image), click Next. 
1. Choose Fixed size, click Next. 
1. Choose a disk size of 20GB. If you don't have sufficient disk space for this then choose the largest disk size that you can. Click Create. 

Your virtual machine will now be created.
## Download an Ubuntu iso image
You can download an Ubuntu iso image [here.](https://ubuntu.com/download/desktop)  It is recommended that you down the latest LTS (Long Term Support) image (at time of writing this is Ubuntu 20.04.2.0 LTS).
## Install the operating system
Start the virtual machine that you have just created. You will be asked to select a startup disk. Choose the Ubuntu iso image that you downloaded earlier. Ubuntu will now install itself onto the virtual machine. Make sure you choose the **Install Ubuntu** option. Choose other options as appropriate.
## Fix screen resize issues
Now that Ubuntu is installed, you'll need to fix the screen resizing issue. 
1. In a terminal window, within your virtual machine, run the following command:
1. `sudo apt install dkms build-essential linux-headers-generic`
1. From the VirtualBox _Devices_ menu select _Install Guest Additions CD image_ .
1.  Click _Run_ when asked if you'd like to run it. 
1. Enter the password that you created when you installed Ubuntu. When the software has completed installing restart the virtual machine. 

Screen resizing should now work correctly.

# Set up a development environment
All of the setup for the development environment should be carried out within the virtual machine that you have created using the above steps.
## Install Wagtail
Wagtail is a django based cms<br>
In a terminal window use the following command to install Wagtail<br>
`pip install wagtail`
## Install Postgres
Postgres is a SQL database<br>
In a terminal window use the following command to install postgres<br>
`sudo apt install postgresql libpq-dev postgresql-client postgresql-client-common`
## Install psycopg2
psycopg2 is a postgres SQL database adapter for python<br>
In a terminal window use the following command to install pyscopg2<br>
`pip install psycopg2`
## Install pgAdmin
pgAdmin is a web based UI for postgres<br>
Follow the instructions [here](https://www.pgadmin.org/download/pgadmin-4-apt/) to install pgAdmin
### Create wagtail database
Now that postres and pgAdmin are installed, create a database called wagtail.<br>
1. Start pgAdmin and login.
1. Add New Server - select the postgres instance that you created earlier.
1. On the new server > Databases, right click and select Create. Give the new database a name of wagtail .
## Install Visual Studio Code
Visual Studio Code is an integrated development environment.<br>
In a terminal window use the following command to install Visual Studio Code<br>
`sudo snap install --classic code`
### Set up Black
Black is a python code formatter.<br>
1. In a terminal window use the following command to install black
1. `pip install black`
1. In Visual Studio Code, _File_ menu choose _Preferences_ > _Settings_
1. Choose _Text Editor_ > _Formatting_ and check the _Save Of Format_ check box
1. Choose _Extensions_ > _Python_, choose _black_ in the _Formatting:Provider_ drop down
### Set up Flake8
Flake8 is a python library which checks code against the pep8 coding standard.<br>
1. In Visual Studio Code, _File_ menu choose _Preferences_ > _Settings_
1. Choose _Extensions_ > _Python_, check the _Linting:Enabled_ check box
1. Check the Linting:Flake8 Enabled check box
1. Check the Linting:Lint On Save check box
# Getting a copy of the code base
You'll need to get access to the nhsuk git repository on azure.<br>
1. Browse to the nhsuk git repository [here](https://dev.azure.com/nhsuk). 
1. Your logon credentials will be <firstname>.<lastname>@nhschoices.net. If you don't know the password to your nhschoices email address, contact NHS Website Service Desk at nhswebsite.servicedesk@nhs.net or 0300 303 5444.
1. Once you can log into the nhsuk git repository if you are setup as a Stakeholder, then you will need to be added as a Basic User - contact Keith Moyo on Slack, he will be able to do this for you.
# Install packages
You will need certain packages installed for developing in Wagtail. All of the following command are run in a terminal window.
## Install python3.9
1. `sudo apt update`
1. `sudo apt install software-properties-common`
1. `sudo add-apt-repository ppa:deadsnakes/ppa`
1. `sudo apt install python3.9`
1. `sudo apt install python3.9-dev `(this is needed to be able to build pyscopg2 later)
1. `sudo apt install python3.9-venv` (might be required for virtual environment stuff)
## Install other packages
* `sudo apt install git`
* `sudo apt install python3-pip`
* `sudo apt install npm`
# Running Wagtail
In a terminal window change directory to the nhsuk.nhsuk-cms folder
## First time
The first time that you run Wagtail cms you will need to build the front end<br>
1. `cd frontend`
1. `npm install`
1. `npm run build`
1. `cd ..`
## Install pipenv
You will need to install pipenv if you don't already have it<br>
`sudo pip3 install pipenv==2020.11.15`
## Setup the environment
1. `pipenv install --ignore-pipfile`
1. `cp example.env .env`
## Setup the database
1. `pipenv shell`
1. `python manage.py migrate`
1. `python manage.py createsuperuser` (user wagtail, password wagtail)
1. `python manage.py create_test_data`
## Run Wagtail server
`python manage.py runserver`<br>
You should now be able to browse to [http://localhost:8000](http://localhost:8000) and see the nhsuk Wagtail site
# Running Wagtail with Kubernetes
In the live environment Wagtail runs in a Docker containers, which are managed by Kubernetes. To run Wagtail code in Docker containers in your development environment you'll need a few things installed. You'll need Docker installed see [here](https://docs.docker.com/engine/install/ubuntu/) for details. You'll also need [Helm ](https://helm.sh/docs/intro/quickstart/) and [Skaffold](https://skaffold.dev/docs/install/) installed. You can install Kubernetes, but I set up using [Minikube](https://skaffold.dev/docs/install/).Once you have all of those components installed, change directory to you nhsuk/nhsuk.nhsuk-cms folder. type `minikube start` and wait for the minikube cluster to start. Now type `skaffold dev --port-forward` and wait for scaffold to deploy. You should now be able to browse to http//127.0.0.1:8000 and see the NHSuk site running locally in your minikube cluster.
# Useful tips
## Add credential manager to git
Adding a credential manager to git will save you from having to repeatedly enter a password for Azure DevOps<br>
In a terminal window use the following commands
1. `sudo apt install libsecret-1-0 libsecret-1-dev`
1. `cd /usr/share/doc/git/contrib/credential/libsecret`
1. `sudo make`
1. `git config --global credential.helper /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret`
## Run unit tests in Visual Studio Code
To get unit tests to work within Visual Studio Code you will need to select python within you pipenv environment<br>
In Visual Studio Code do the following
1. _Ctrl + P_
1. Type _Python: Select Interpreter_
1. Select the python in you pipenv environment
# Other options
## Windows Only
It is possible to set up a Wagtail development environment in Windows. You can use VS Code or Visual Studio. You may need to install python and utilities such as git. If you plan on running docker/kubernetes on Windows you'll need to install Docker Desktop. In order to do this you'll need to be running Windows Professional or Enterprise. You'll need to configure Hyper-V. There have been some issues with running VirtualBox while having Hyper-V enabled, but it is possible to get this combination running.
## Windows and WSL2
It is possible to set up a Wagtail development environment using Windows (where you will run Visual Studio) and WSL2, where the python code resides. This setup has been shown to work, but the setup was not the easiest.
## Linux machine
If you have access to a PC/laptop running linux then you can follow the instructions about, for setting up your environment in a VM. The setup is the same. I've tried setting up the Wagtail development environment on a Raspberry Pi4 running Ubuntu. The setup on the Raspberry Pi is slightly different, due to the ARM archetecture you'll need different builds of code, but everything does work, including VS Code. NB Even an overclocked RPi4 with 8GB ram, the desktop experience is not very fast.






