The **F**ast **IN**tention **A**gnostic **LE**arning **S**erver (FINALES) is a message broker for coordinating communication in big scientific projects.

Through the endpoints of the FINALES REST-API, the tenants (implemented as clients) can send requests for data or materials, view the requests currently pending in the server, and post the results requested by others.
Each tenant is "intention agnostic", in the sense that it doesn't need to know the broader context of a given request.
It will decide to service it or not depending on the individual specifications alone (can it produce that type of measurement? can it go to the given temperature? can the requester afford the cost of the measurement?).

Below you will find the basic installation instructions of the package.
Please check the rest of the documentation in the [wiki of the project](https://github.com/BIG-MAP/FINALES2/wiki) for instructions on how to:
 * [Manage a FINALES server]() (for admins)
 * [Interact with a FINALES server]() (for tenants).


## Installation and working environment

Providing a generalized way of deploying a service is far from being an easy task, and there is a whole field of work in software engineering dedicated to DevOps.
In order to facilitate the process as much as possible, together with the FINALES code we provide a Dockerfile to set up a containerized environment to run the server.

The first step in any case will be to download the code from the [github repository](https://github.com/BIG-MAP/FINALES2), for example:

``` console
user@computer$ git clone git@github.com:BIG-MAP/FINALES2.git
```  

### System-wide Installation

Open a terminal and navigate to the folder containing the repository.
Run `pip install -e ./` to install the package as an editable package, which applies changes to your local clone of the repository. You can also use `pip install ./` or `pip install .` to install it in non-editable mode, which is more advisable for deployment, but not for development.

### Docker Container

Alternatively, you can use the `Dockerfile` to create an image that docker can later use for starting more isolated containers:

``` console
user@computer$ docker build -t finales_image .
```

Note that here we are assigning it a tag/name `finales_image`, but you can change that as long as you are consistent with that in the other commands.
You should be able to see the new image by running:

``` console
user@computer$ docker images
REPOSITORY                       TAG         IMAGE ID       CREATED         SIZE
finales_image                    latest      85fb8f04d4d0   22 hours ago    1.52GB
<none>                           <none>      3e400e580953   23 hours ago    1.18GB
<none>                           <none>      62f0f7822bad   4 days ago      2.57GB
```

Now you need to start the container.
The first time you do this, you will need to provide all the necessary configurations that you want it to have.
For the following example we will want to...
 - Give a recognizable name for the container (`finales_container`)
 - Expose the ports 8888 and 13371 inside the container (the first for the jupyterlab interface, the second for the fast-api server).
 - Set up the environment variable for using the bash shell

Here is the command to do all that:

``` console
user@computer$ docker run --name finales_container -p 8888:8888 -p 13371:13371 --env SHELL="/bin/bash" finales_image 
[I 2023-07-13 07:34:37.004 ServerApp] jupyterlab | extension was successfully linked.
[I 2023-07-13 07:34:37.007 ServerApp] nbclassic | extension was successfully linked.
[I 2023-07-13 07:34:37.008 ServerApp] Writing Jupyter server cookie secret to /root/.local/share/jupyter/runtime/jupyter_cookie_secret
[I 2023-07-13 07:34:37.313 ServerApp] notebook_shim | extension was successfully linked.
[I 2023-07-13 07:34:37.353 ServerApp] notebook_shim | extension was successfully loaded.
[I 2023-07-13 07:34:37.353 LabApp] JupyterLab extension loaded from /opt/conda/lib/python3.9/site-packages/jupyterlab
[I 2023-07-13 07:34:37.353 LabApp] JupyterLab application directory is /opt/conda/share/jupyter/lab
[I 2023-07-13 07:34:37.355 ServerApp] jupyterlab | extension was successfully loaded.
[I 2023-07-13 07:34:37.360 ServerApp] nbclassic | extension was successfully loaded.
[I 2023-07-13 07:34:37.360 ServerApp] Serving notebooks from local directory: /root
[I 2023-07-13 07:34:37.360 ServerApp] Jupyter Server 1.13.5 is running at:
[I 2023-07-13 07:34:37.360 ServerApp] http://c7f4415cd603:8888/lab?token=cb21e5218bd24a71b1d5ea2a1a608c5d927adb339a8d651f
[I 2023-07-13 07:34:37.360 ServerApp]  or http://127.0.0.1:8888/lab?token=cb21e5218bd24a71b1d5ea2a1a608c5d927adb339a8d651f
[I 2023-07-13 07:34:37.360 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 2023-07-13 07:34:37.363 ServerApp] 
    
    To access the server, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/jpserver-1-open.html
    Or copy and paste one of these URLs:
        http://c7f4415cd603:8888/lab?token=cb21e5218bd24a71b1d5ea2a1a608c5d927adb339a8d651f
     or http://127.0.0.1:8888/lab?token=cb21e5218bd24a71b1d5ea2a1a608c5d927adb339a8d651f

```

You can see the container was launched correctly and it started the jupyterlab interface.
You can access it by copy-pasting the web link in your browser (`http://127.0.0.1:8888/lab?token=...`).
Note that this terminal will now be blocked by the container until you press `CTRL+C` (which will stop the container).
But if you open a different terminal you should be able to see the container running as well:

``` console
user@computer$ docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                  PORTS                                              NAMES
c7f4415cd603   finales_image          "jupyter-lab --ip=0.…"   12 minutes ago   Up 7 seconds            0.0.0.0:8888->8888/tcp, 0.0.0.0:13371->13371/tcp   finales_container
```

If you need to stop the container, you can later start it again with the `docker start` command.
We will do it with the "attach" option, that will block the terminal again, but will also show all the log of events inside of the container.

``` console
user@computer$ docker start -a finales_container
[I 2023-07-13 07:47:04.387 ServerApp] jupyterlab | extension was successfully linked.
[I 2023-07-13 07:47:04.389 ServerApp] nbclassic | extension was successfully linked.
[I 2023-07-13 07:47:04.515 ServerApp] notebook_shim | extension was successfully linked.
[I 2023-07-13 07:47:04.530 ServerApp] notebook_shim | extension was successfully loaded.
[I 2023-07-13 07:47:04.530 LabApp] JupyterLab extension loaded from /opt/conda/lib/python3.9/site-packages/jupyterlab
[I 2023-07-13 07:47:04.530 LabApp] JupyterLab application directory is /opt/conda/share/jupyter/lab
[I 2023-07-13 07:47:04.532 ServerApp] jupyterlab | extension was successfully loaded.
[I 2023-07-13 07:47:04.534 ServerApp] nbclassic | extension was successfully loaded.
[I 2023-07-13 07:47:04.534 ServerApp] Serving notebooks from local directory: /root
[I 2023-07-13 07:47:04.534 ServerApp] Jupyter Server 1.13.5 is running at:
[I 2023-07-13 07:47:04.534 ServerApp] http://c7f4415cd603:8888/lab?token=827bb821a7ac63cc27577b5767e5f97e057f0af91823103f
[I 2023-07-13 07:47:04.534 ServerApp]  or http://127.0.0.1:8888/lab?token=827bb821a7ac63cc27577b5767e5f97e057f0af91823103f
[I 2023-07-13 07:47:04.534 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 2023-07-13 07:47:04.536 ServerApp] 
    
    To access the server, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/jpserver-1-open.html
    Or copy and paste one of these URLs:
        http://c7f4415cd603:8888/lab?token=827bb821a7ac63cc27577b5767e5f97e057f0af91823103f
     or http://127.0.0.1:8888/lab?token=827bb821a7ac63cc27577b5767e5f97e057f0af91823103f

```




# Usage

 1. Capabilities of the server
 2. Submitting requests and getting the results
 3. Connecting as a tenant providing data (intention-agnostic tenant)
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

## Connecting as a tenant providing data (intention-agnostic tenant)
Follow the instructions in this section, if your tenant shall be operated in an intention-agnostic way during the operation of the MAP. This applies to tenants providing experimental data as well as computational results.

Your tenant needs to provide the following abilities to be able to communicate with FINALES:
* **Login to FINALES**\
The tenant needs to be able to login to the server. The login is achieved using the `\authenticate` endpoint of FINALES providing a username and password. For this to work, a user for the tenant needs to be registered beforehand following the instructions given in the section "User registration" of this Wiki.
The call for logging in should read as follows:
```python
access_information = requests.post(
                (
                    f"http://<FINALES_host>:"
                    f"<FINALES_port>/user_management/authenticate/"
                ),
                data={
                    "grant_type": "",
                    "username": f"<username>",
                    "password": f"<password>",
                    "scope": "",
                    "client_id": "",
                    "client_secret": "",
                },
                headers={
                    "accept": "application/json",
                    "Content-Type": "application/x-www-form-urlencoded",
                },
            )
```
The information enclosed by `<>` is provided to you by the server and user administrator.
Based on the output of this call, an autorization header needs to be assembled according to the following scheme:
```python
access_information = access_information.json()
{
                "accept": "application/json",
                "Authorization": (
                    f"{access_information['token_type'].capitalize()} "
                    f"{access_information['access_token']}"
                ),
}
```
This Authorization header needs to be updated after each new login and must be provided to every endpoint. For examples on how to pass it on, please see the following code examples in this section.

An example of the use of this call in the context of a tenant can be found in the [reference tenant](https://github.com/BIG-MAP/FINALES2/blob/b19a5edaf8f84fa8c7431eaa15c52c87f878ce98/src/FINALES2/tenants/referenceTenant.py#L41). An example of how to assemble and use the authentication header can be found in the [reference tenant](https://github.com/BIG-MAP/FINALES2/blob/b19a5edaf8f84fa8c7431eaa15c52c87f878ce98/src/FINALES2/tenants/referenceTenant.py#L61).

* **Pull pending requests from FINALES**\
The pending requests may be pulled using the `\get_pending_requests` endpoint. The endpoint allows to filter the pending requests for a quantity and method, which may be passed as parameters. This endpoint should be called repeatedly in a time interval. The tenant developer is free to define the interval for the requests. This interval is not predefined by FINALES.
The call for getting pending requests should read as follows:
```python
pendingRequests = requests.get(
            f"http://<FINALES_host>"
            f":<FINALES_port>/pending_requests/",
            params={},
            headers=<authorization_header>,
        )
```
The `<authorization_header>` is the one you created after the login.
An example of the use of this call in the context of a tenant can be found in the [reference tenant](https://github.com/BIG-MAP/FINALES2/blob/b19a5edaf8f84fa8c7431eaa15c52c87f878ce98/src/FINALES2/tenants/referenceTenant.py#L187).

* **Filter the requests**\
The tenant needs to be able to filter the requests obtained from the `\get_pending_requests` endpoint to assure, that they correspond to its capabilities. This requires at least to check the request against the limitations of the tenant. If the prefiltering function of the endpoint is not used, filtering by the quantity and method is additionally required to be done by the tenant.
* **Select request(s) to work on**\
Once the feasibility of a request is ensured, the tenant needs to select one or several requests to process. Whether requests are processed one by one or batchwise depends on the typical mode of operation of the tenant.
* **Processing the request**
In order to process a request, the tenant needs to provide a functionality to perform its method to produce the requested quantity based on the input schema as it was previously defined for the respective quantity and method in the schemas repository https://github.com/BIG-MAP/FINALES2_schemas.

Parts of these functionalities are provided in the `Tenant` class defined in `src/FINALES2/tenants/referenceTenant.py`. This class may be set up providing the following information:
* `general_meta: GeneralMetaData`\
This field comprises a name and a short description of the tenant.
* `quantities: dict[str, Quantity]`\
This field lists all the quantities, which the tenant can deliver. The `Quantity` objects comprise a method for the respective quantity.
* `sleep_time_s: int`\
This field defines the time interval, after which the tenant pulls the pending requests.
* `tenant_config: Any`\
This field allows to provide information regarding the configuration of the tenant used for the current session. The form, in which the configuration is provided, is currently free to be selected by the developer. This field is thought to e.g. comprise an ID of a commit defining the version of the code.
* `run_method: Callable`
The method provided in this key is the one used by the tenant to run it's method. If the tenant provides several methods, this function needs to be parametrized to allow calling the same function for executing different methods.
* `prepare_results: Callable`
This field takes a function, which translates the output of the respective `run_method` function to the format, which can be processed to FINALES. This means, this function needs to fit the output of `run_method` into the output format secified fo the quantity and method in https://github.com/BIG-MAP/FINALES2_schemas.
* `FINALES_server_config: ServerConfig`
In this field, the information regarding FINALES is stored to define the host and port, to which the communication of the tenant needs to be addressed.
* `end_run_time: Optional[datetime]`
This field allows to define a time, after which the tenant does not collect further requests from the server and will not process any further requests. This may be used e.g. to implement working hours or schedule maintenance tasks like restocking consumables in experimental tenants.
* `authorization_header: Optional[dict]`
This field is auto-populated by the tenant upon login to FINALES and does not need to be provided by the developer when instantiating the tenant.
* `operator: User`
This field collects the user associated as the operator of the tenant. This should be a user associated with a human operator responsible for the tenant and should serve mainly to enable communication between the different operators in case of malfunctions of tenants.
* `tenant_user: User`
This field represents a user assigned for the tenant itself, which it uses to login for pulling requests and posting results.
* `tenant_uuid: str`
This ID is assigned to the tenant upon registration according to the instructions given in the section "Tenant registration" in this Wiki. This ID needs to be stored in this field to be able to add it to posted requests.

**The reference tenant is currently implemented for intention-agnostic tenants providing experimental results only. It does (not yet) support posting requests to and retrieving results from FINALES.**

## Posting results
After processing a request, the tenant needs to post its results in the format as it is defined for the respective quantity and method in the schemas repository https://github.com/BIG-MAP/FINALES2_schemas wrapped in `data` field of the `Result` object as defined in `src/FINALES2/server/schemas.py`.
The call for posting results should read as follows:
```python
_postedResult = requests.post(
            f"http://<FINALES_host>"
            f":<FINALES_port>/results/",
            json=result,
            params={},
            headers=<authorization_header>,
        )
```
An example of the use of this call in the context of a tenant can be found in the [reference tenant](https://github.com/BIG-MAP/FINALES2/blob/b19a5edaf8f84fa8c7431eaa15c52c87f878ce98/src/FINALES2/tenants/referenceTenant.py#LL219C9-L225C10).