This article show how to install walle manually.
This is can be useful for testing.

In this document will be shows how to install walle to the VM, but it can be used for installation on any machine with Linux. In this case you can skip first step.

In this article Ubuntu distribution will be used.

Script for more convenient installation you can found in walle repository in folder **scripts**

## Create virtual machine
On any cloud platform, create VM with Ubuntu 14.04 at least with 1CPU and 2Gb RAM.
This VM must have Floating IP address.
Assume this VM has IP address **vm_ip**

Login to the installed VM
> ssh -i mykey.pem ubuntu@**vm_ip**  

Of course you must know private key **mykey.pem**

All next steps will be doing on the VM.

## Install required software

> sudo apt-get update

> sudo apt-get upgrade

> sudo apt-get install libxml2-dev libxslt1-dev python-virtualenv python-dev libpq-dev git

## Install cloudify manager
Each walle service works with cloudify manager. Thus we must install one.
If you have installed cloudify manager, you can skip this step.

### Prepare environment
> cd ~

> virtualenv cloudifyenv

> source cloudifyenv/bin/activate

Install cloudify command line utility

> wget http://gigaspaces-repository-eu.s3.amazonaws.com/org/cloudify3/get-cloudify.py

> python get-cloudify.py --version=3.4

Clone repository with manager blueprint

> git clone https://github.com/cloudify-cosmo/cloudify-manager-blueprints

If you installed manager to the datacenterd hosting, you can use special version for this hosting.
This is usual cloudify manager 3.4, with added option for using existing router and manager network.
Also inputs has predefined IDs for image and flavor.

> git clone https://github.com/kostya13/manager-blueprint-for-datacentred cloudify-manager-blueprints

> cd cloudify-manager-blueprints

Edit inputs file:

>vi inputs.yaml

Deploy cloudify manager

>  cfy bootstrap -p openstack-manager-blueprint.yaml -i inputs.yaml

Exit from cloudify enviroment

> deactivate

## Install Walle

Prepare virtual env for walle service 

> cd ~

> virtualenv walleenv

> source walleenv/bin/activate


Clone repo

> git clone https://github.com/Cloudify-PS/walle-service

> cd walle-service/walle-api-server

Install requirement packages

> pip install -r requirements.txt

Install walle

> pip install .

### Configure walle

Before use walle must be configured
Walle has two type of configuration
- Enviroment configuration
- Database configuration

### Enviroment configuration
First we must configure environment. This type of configuration is doing
with environment variables.

Walle has default configuration.
- Default database: SQlite
- Default database file: /tmp/walle.db
- Default log file: /tmp/walle-api.log

If you want change it,
you must edit file ***configuration.sh**.
And run one in each bash session.

> source configuration.sh

The custom configuration will be used.

#### Database configuration

This type is doing with **walle-manage** utility.

First, setup variables:

> export ENDPOINT_URL="https://compute.datacentred.io:5000"

> export TENANT_NAME="admin"

> export CLOUDIFY_HOST="172.25.1.75"

Prepare database:
> walle-manage db upgrade

Add endpoint:
> walle-manage endpoints add --endpoint-url $ENDPOINT_URL --type openstack

Add tenant:
> walle-manage tenants add --endpoint-url $ENDPOINT_URL --type openstack --cloudify-host $CLOUDIFY_HOST --cloudify-port 80 --tenant $TENANT_NAME

Configure limits:
> walle-manage limits add --endpoint-url $ENDPOINT_URL --type openstack --tenant $TENANT_NAME --hard 100 --soft 90 --limit-type deployments

Add approved plugins:
> walle-manage approved-plugins add --from-file ../approved_plugins/approved_plugins_description.yaml

Add user for walle management:
> walle-manage users add --user root --password root

Now walle ready to run.
Run walle:

> walle-service

Press _Ctrl+C_ for stop service.

Usally **walle-service** must bu running in foreground, you can do it

> walle-service &

Or use separate bash session. Don't fogot run
> source configuration.sh

if you using non default configration.

Also you can use utulity **tmux** for run several bash session in one ssh session.
[More details about tmux.](https://tmux.github.io/)

For testing is not neccessery use gunicorn.
But if you want it, it can be installed and used:
> pip install gunicorn

> source configuration.sh

> gunicorn -w ${WALLE_WORKERS} -b ${WALLE_HOST}:${WALLE_PORT} walle_api_server.cli.app:app

### Install cli
For interact with walle service you must have atleast cli utility.

Install wallecfy:
> cd ~

> git clone https://github.com/Cloudify-PS/cloudify-walle-cli

> cd cloudify-walle-cli

> pip install .

**wallecfy** has similar commands as **cfy**.

Also wallecfy repo contains simple example for testing.

> cd examples

Edit inputs

> vi inputs.yaml

Upload blueprint

> wallecfy blueprints upload -b nodecellar -f blueprint.yaml

Create deployment

> wallecfy deployments create -d nodecellar -b nodecellar -i inputs.yaml

Start execution

> wallecfy executions start -w install -d nodecellar

### Install ui

Also you can use walle service with usual cloudify manager ui.

> mkdir www

> cd www

Unpack it:

Download ui:

> wget https://github.com/kostya13/binary-archive/raw/master/walle-ui.tar.gz

> tar zxvg walle-ui.tar.gz

Install nginx

> sudo apt-get install nginx

Stop service

> sudo service nginx stop

Copy this to file /etc/nginx/sites-enabled/default:

    upstream hpwidget-backend {
         server localhost:5000; 
       }
    server {
       listen        80;
       access_log    /var/log/nginx/access.log;
       error_log     /var/log/nginx/error.log;
       error_page    404    /404.html;
       error_page    503    /503.html;
       rewrite  ^/$  /index.html  last;
       location /backend{
          proxy_pass http://hpwidget-backend;
       }
     location / {
      autoindex off;
      root /home/ubuntu/www/;
     }
    }


Start service

> sudo service nginx start

In browser open **vm_ip**  


Thats all.