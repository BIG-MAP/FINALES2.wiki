This section contains the instructions on how to manage a FINALES server.
This includes:
* [Adding users](https://github.com/BIG-MAP/FINALES2/wiki/Instructions-for-Admins#how-to-add-a-new-user)
* [Adding limitations](https://github.com/BIG-MAP/FINALES2/wiki/Instructions-for-Admins#how-to-add-a-new-capability)
* [Registering tenants](https://github.com/BIG-MAP/FINALES2/wiki/Instructions-for-Admins#how-to-register-a-new-tenant)

It is assumed that you already have the FINALES package [installed in a working environment]().
Additionally, if this the first time starting the instance, you will need to first create the database by running:

``` console
(base) root@container$ finales db init
```

As long as you have the database, you can start the server by running:

``` console
(base) root@container$ finales server start
```

This will block the current terminal (you can stop the server by pressing CTRL+C).
Note that you can make changes in the server (creating new users, adding capabilities, registering tenants) without the need to stop and restart it.

Alternative names for this page:
* Guidelines for Admins
* Manual for Admins
* How-to manage FINALES

## How-to add a new user

The user represents the credentials required to access the endpoints of the server.
You can create a new user by running:

``` console
(base) root@container$ finales db add user <username>
```

The command line will prompt you for the password twice (or you can also provide it as `--password <password>`, but it won't be hidden in the prompt this way).

## How-to initialize the db
Initializing the empty db file with the relational structure run 
``` console
(base) root@container$ finales db init
```
Note that if a database has already been initialized and not deleted, the original database is not overwritten.
## How-to add/alter capability
We define a capability as a quantity/method pair accompanied by a json schema defining with the pair, the necessary limitations and the structure of the subsequent output. If the schema for the capability is ready you run
``` console
(base) root@container$ finales db add capability --input-filepath <filepath>
```
where filepath is the path for the json schema.

Note that is is not possible to add another capability with the same quantity/method pair. Once the capability is registered it will be defined in the database in "is_active=1". If you wish to change change the json schema perhaps to expand the limitations of a variable, we need to alter this state.
Using the command 
``` console
(base) root@container$ finales db alter-state deactivate-capability --input-method-name <method_name>
```
When passing the method, you are asked if you want to proceed, since this action is irreversible in db.
Once a capability is in the state "is_active=0", the quantity/method pair is no longer occupied in the MAP.
You can therefore now add the capability using the new schema. If you wish to see what capabilities are in the MAP without accessing the db file, start the server and use the endpoint "GET/capabilities".

Deactivating a capability should only be done if strictly necessary. Since some tenants might have stated their services to be defined by this capability entry, the server admin must activate a new instance of the tenants affected by this.

## How-to register/alter_state of a tenant
Registration of a tenant is done in the same fashion as capability, using the command
``` console
(base) root@container$ finales db add tenant --input-filepath <filepath>
```
In this file the capabilities the tenant will be providing are stated as well as stated limitations.
It is therefore not possible to add tenant with capabilities that have not been added to the MAP already.
The tenant name described in the json schema file must be unique to the MAP.

As for the capabilities we control the availability of the tenant through an "is_active" column in the db.
Upon registration "is_active=1" is assumed. Using the endpoint GET/limitations will now expose the limations of the tenant related to the capabilites it is registered to.
If a tenant has to go offline for a longer period of time, perhaps due to leakage in an experimental setup, we can change the "is_active" state to 0 using
``` console
(base) root@container$ finales db alter-state tenant --input-uuid <uuid> --input-boolean <bool>
```
The input boolean is the new status you wish the tenant to have. It is important to now, that this action is reversible unlike the case for capabilities.
If the uuid for the tenant is not available at hand you can retrieve using 
``` console
(base) root@container$ finales db get tenant-uuid
```
which returns uuid for all tenants, with an optional argument '--input-name <tenant_name>'.


## How-to start the server
Initialize the server using the command
``` console
(base) root@container$ finales server start --ip <ip> --port <port>
```
and input the ip address and port for the server.