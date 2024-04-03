To ease the development of new tenants, a reference tenant has been provided in the repository in the folder src/FINALES2/tenants.
Since the tenant communication with the server is done entirely through HTTP protocols, a tenant does not need to be implemented in Python as the reference tenant.

## How-to register users, capabilities, or tenants

### User registration

The registration of users is handled through the FINALES server admin, who will add users to a database with information received by email.

For registration send an email with the following information:
> To: the admin\
Subject: FINALES new user registration

Necessary information in email: 
> New user to be registered to FINALES with the following specifications:\
username: "ExampleUsername"\
password: "ExamplePassword"\
Usergroup: NOT YET IMPLEMENTED

### Tenant registration
If the tenant has not made sure their capability is present in FINALES, first follow "How to add new schemas for my quantity and method" at https://github.com/BIG-MAP/FINALES2_schemas.

.....

## How-to authenticate with the server
...

Note that all endpoints in FINALES requires user authentication.
## How-to check the capabilities of the server
Call the endpoint /capabilities/ which retrieves all capabilities currently in the MAP. You can filter for currently_available, which will allow you to also retrieve the capabilities that are registered but not active anymore. The endpoint returns a list of dictionaries with the capabilities with the information
``` python
[
  # There will be a list of objects, each with a different (quantity, method) pair,
  # for describing the different capabilities of the server
  {
    "quantity": str,
    # this is the name of the quantity

    "method": str,
    # this is the name of the method used to obtain the quantity

    "json_schema_specifications": dict,
    # this is a json schema that describes what the dictionary of parameters
    # for the method should look like

    "json_schema_result_output": dict,
    # this is a json schema that describes what the output dictionary in the
    # posted results should look like
  }
]
```

## How-to check the limitations of the server

## How-to submit a new request and track it

## How-to check the pending requests

## How-to post a result

## How-to check the results available