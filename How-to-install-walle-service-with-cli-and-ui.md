This document describe how to install walle manually.
This is can be useful for testing.

This document describe how to install walle to the VM, but it can be used for installation on any machine with Linux. In this case you can skip first step.

In this article Ubuntu distribution will be used.

Script for more convient installation you can found at: ???????????

## Create virtial machine
On any cloud platfotm, create VM with Ubuntu 14.04 atleast with 1CPU and 2Gb RAM.
This VM must have Floating IP address.
Assume this VM has IP address **vm_ip**

Login to the installed VM
> ssh -i mykey.pem ubuntu@**vm_ip**  

Ofcourse you must know private key **mykey.pem*

All next steps will be doing on the VM.

## Install cloudify manager
Each walle service works with cloudify manager. Thuse we must install one.
If you have installed loudify manager, you can skip this step.

### Prepare enviroment
> cd ~

> sudo apt-get install virtualenv

> virtualenv cloudifyenv

> source cloudifyenv/bin/activate

Install cloudify command line utility

> wget get_clpodify.py

> python get_cloudify.py --version=3.4

Clone repository with manager blueprint

> git clone ......

> cd .....

Edit inputs file

>vi inputs-openstack.yaml

Deploy cloudify manager

> cfy bootstrap ....

Exit from cloudify enviroment

> deactivate

## Install Walle

Prepare virtual env for walle service 

> cd ~

> virtualenv walleenv

> source walleenv/bin/activate


Clone repo

> git clone https://github.com/Cloudify-PS/walle-service

> cd walle-service

Install requirement packages

> pip install -r requirements.txt

Install walle

> pip install .

### Configure walle

Before use walle must be configured
Walle has two type of configuration
- Enviromen configuration
- Database configuration

### Enviroment configuration
First we must configure envirment. This type of configuration is doing
with envirment variables.

Walle has default configuration. If you want change it,
youm must wdit file ***configuration.sh**.
And run one in each bash session.

> source configuration.sh

The custom configuration will be used.

#### Database configuration

This type is doing winth **walle-manage** utility.


### Install cli
### Install ui