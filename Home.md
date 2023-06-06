FINALES (**F**ast **IN**tention **A**gnostic **LE**arning **S**erver) is a message broker for orchestrating big scientific experimental projects by mediating communication between clients called Tenants.
Through the endpoints of the FINALES REST-API, tenants can send requests for experimental data or materials, view the requests currently pending in the server, and post the results requested by others.
Each tenant is "intention agnostic" in the sense that it doesn't need to know the broader context of a given request: it will decide to service it or not depending on the individual specifications alone (can it produce that type of measurement? can it go to the given temperature? can the requester afford the cost of the measurement?).

# Usage

 1. Capabilities of the server
 2. Submitting requests and getting the results
 3. Subscribing as a producer of results
 4. Posting results

## Capabilities of the server

The server has two endpoints that can provide information about what kinds of results the currently subscribed tenants are able to produce, as well as the limitations on the conditions in which they can work (min/max temperature, available chemicals, etc).

The first one is the `/capabilities` endpoint. It contains the information that defines a methodology:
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

## Submitting requests and getting the results

## Subscribing as a producer of results

## Posting results