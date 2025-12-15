The **F**ast **IN**tention **A**gnostic **LE**arning **S**erver (FINALES) is a message broker for coordinating communication in big scientific projects.

Through the endpoints of the FINALES REST-API, the tenants (implemented as clients) can send requests for data or materials, view the requests currently pending in the server, and post the results requested by others.
Each tenant is "intention agnostic", in the sense that it doesn't need to know the broader context of a given request.
It will decide to service it or not depending on the individual specifications alone (can it produce that type of measurement? can it go to the given temperature? can the requester afford the cost of the measurement?).

In this Wiki you will find the basic [installation instructions](2_Installation-and-working-environment.md) of the package.
Please check the rest of the documentation in the [wiki of the project](https://github.com/BIG-MAP/FINALES2/wiki) for instructions on how to:
 * [Manage a FINALES server](3_Instructions-for-Admins.md) (for admins)
 * [Interact with a FINALES server](5_Instructions-for-Tenants.md) (for tenants).

## Design principles of the server
The server release 1.0.0 employs a comprehensive relational database design shown below
![finales_db_table_scheme](https://github.com/BIG-MAP/FINALES2/assets/33518803/76098210-a471-444f-a206-41695880ba99)
By utilising uuid's, timestamps and logging tables the server employs an (almost) append only structure.
For the append only structure to be enforced is_active columns in the request and results table should be handled by logging tables, which is planned for the next release(small changes to the status columns are also needed). The (almost) append only design and timestamps allow for easy traceability and reproducibility in a server campaign.

### uuid
As shown in the figure above each tenant, request and result will be associated with a uuid. These uuid's are employed as primary keys and map tables to eachother through foreign keys. These keys will identify any tenant, request and result in the server, which will be used as the id of specific objects in a final ontology mapping.

### Copyright
Code that have specifically been written by DTU employees is a copyright © 2023 Technical University of Denmark.