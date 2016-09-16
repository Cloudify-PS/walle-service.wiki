# Overview

Any user, who was logined in walle, can have one of two roles:
* user
* administrator

By default role is 'user'.

If we want create user as walle administrator, we must add user id to special table.

# Assign user as administrator

Add user to 'userright' table with right 'admin'.

> walle-manage userright add ....

Also we can add right 'plugin' and 'tenant', for ability edit tables 'approved_plugins' and 'tenants'.
Therefore admin can be 'readonly'. In this case admin can only view overall information.

## What user can do

* view data belongs to user's tenant: blueprints, deployment, executions, event.
* operate with blueprints and deployments: upload, create, delete
* start and stop execution

## What administrator can do

* if administrator has right 'approved_plugins' and 'tenants' he can edit corresponding tables.
* can view blueprints and deployments from all cloudify managers, registered in walle.