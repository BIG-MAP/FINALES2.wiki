* How-to [set up a FINALES server](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-set-up-a-finales-server)
* How-to [add a new capability](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-add-a-new-capability)
* How-to [add a new tenant](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-add-a-new-tenant)
* How-to [submit a request](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-submit-a-request)

## How-to set up a FINALES server

Providing a generalized way of deploying a service is far from being an easy task, and there is a whole field of work in software engineering dedicated to DevOps.
In order to facilitate the process as much as possible, together with the FINALES code we provide a Dockerfile to set up a containerized environment to run the server.

The first step in any case will be to download the code from the [github repository](https://github.com/BIG-MAP/FINALES2), for example:

``` console
user@computer$ git clone git@github.com:BIG-MAP/FINALES2.git
```  

Then you can use the `Dockerfile` to create the image that docker can later use for starting the containers:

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

```
docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                  PORTS                                              NAMES
c7f4415cd603   finales_image          "jupyter-lab --ip=0.…"   12 minutes ago   Up 7 seconds            0.0.0.0:8888->8888/tcp, 0.0.0.0:13371->13371/tcp   finales_container

```


``` console
(base) root@container$ finales server start --ip 0.0.0.0
```

Starting a FINALES server is quite easy once you have set up the correct environment.
For example, one could just (1) clone the repository, (2) create a virtual environment and (3) pip install the package there.
For starting the server the only command necessary is then:

```
$ finales server start
```

## How-to add a new capability

## How-to add a new tenant

## How-to submit a request