The **F**ast **IN**tention **A**gnostic **LE**arning **S**erver (FINALES) is a message broker for coordinating communication in big scientific projects.

Through the endpoints of the FINALES REST-API, the tenants (implemented as clients) can send requests for data or materials, view the requests currently pending in the server, and post the results requested by others.
Each tenant is "intention agnostic", in the sense that it doesn't need to know the broader context of a given request.
It will decide to service it or not depending on the individual specifications alone (can it produce that type of measurement? can it go to the given temperature? can the requester afford the cost of the measurement?).

Below you will find the basic installation instructions of the package.
Please check the rest of the documentation in the [wiki of the project](https://github.com/BIG-MAP/FINALES2/wiki) for instructions on how to:
 * [Manage a FINALES server]() (for admins)
 * [Interact with a FINALES server]() (for tenants).
