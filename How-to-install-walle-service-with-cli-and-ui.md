This document describe how to install walle manually.

This document describe how to install walle to the VM, but it can be used for installation on any machine with Linux. In this case you can skip first step.

In this artive Ubunu will be used.

## Create virtial machine
On any cloud platfotm Create VM with Ubuntu 14.04 and atlest with 1CPU and 2Gb RAM.
This VM must have Floating IP address.
Assume this vm has IP address **vm_ip**

Login to the installed VM
> ssh -i mykey.pem ubuntu@**vm_ip**  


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



## Install Walle
### Configure walle
### Install cli
### Install ui