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

The command line will prompt you for the password twice (or you can also provide it as `--password <password>`, but it won't be hidden this way).

## How-to add a new capability

## How-to register a new tenant