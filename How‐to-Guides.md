* How-to [set up a FINALES server](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-set-up-a-finales-server)
* How-to [add a new capability](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-add-a-new-capability)
* How-to [add a new tenant](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-add-a-new-tenant)
* How-to [submit a request](https://github.com/BIG-MAP/FINALES2/wiki/How%E2%80%90to-Guides#how-to-submit-a-request)

## How-to set up a FINALES server

Starting a FINALES server is quite easy once you have set up the correct environment.
For example, one could just (1) clone the repository, (2) create a virtual environment and (3) pip install the package there.
For starting the server the only command necessary is then:

```
$ finales server start
```

However, the setup of a standardized a reproducible environment could be challenging for some use cases.
To help with this, together with the code we also include a Dockerfile to build a default environment for deploying and developing finales.
The first thing you need to do after downloading or cloning the repository is to create the image that docker is going to use for starting the containers:

``` console
$ docker build -t finales_image .
```

Note that here we are assigning it a tag/name `finales_image`, but you can change that as long as you are consistent for the other commands.
You should be able to see the new image by running:

``` console
$ docker images
REPOSITORY                       TAG         IMAGE ID       CREATED         SIZE
finales_image                    latest      85fb8f04d4d0   22 hours ago    1.52GB
<none>                           <none>      3e400e580953   23 hours ago    1.18GB
<none>                           <none>      62f0f7822bad   4 days ago      2.57GB
```

Now you need to start the container.
The first time you do this, you will need 

``` console
$ docker run -p 8888:8888 -p 13371:13371 --env SHELL="/bin/bash" finales_image

[I 2023-07-11 14:30:42.421 ServerApp] jupyterlab | extension was successfully linked.
[I 2023-07-11 14:30:42.422 ServerApp] nbclassic | extension was successfully linked.
[I 2023-07-11 14:30:42.423 ServerApp] Writing Jupyter server cookie secret to /root/.local/share/jupyter/runtime/jupyter_cookie_secret
[I 2023-07-11 14:30:42.643 ServerApp] notebook_shim | extension was successfully linked.
[I 2023-07-11 14:30:42.661 ServerApp] notebook_shim | extension was successfully loaded.
[I 2023-07-11 14:30:42.661 LabApp] JupyterLab extension loaded from /opt/conda/lib/python3.9/site-packages/jupyterlab
[I 2023-07-11 14:30:42.661 LabApp] JupyterLab application directory is /opt/conda/share/jupyter/lab
[I 2023-07-11 14:30:42.663 ServerApp] jupyterlab | extension was successfully loaded.
[I 2023-07-11 14:30:42.667 ServerApp] nbclassic | extension was successfully loaded.
[I 2023-07-11 14:30:42.667 ServerApp] Serving notebooks from local directory: /root
[I 2023-07-11 14:30:42.667 ServerApp] Jupyter Server 1.13.5 is running at:
[I 2023-07-11 14:30:42.667 ServerApp] http://7085aba9d4db:8888/lab?token=6379a29161b1919cf8af1beb5de6798ac7eed0ac57bd95db
[I 2023-07-11 14:30:42.667 ServerApp]  or http://127.0.0.1:8888/lab?token=6379a29161b1919cf8af1beb5de6798ac7eed0ac57bd95db
[I 2023-07-11 14:30:42.667 ServerApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 2023-07-11 14:30:42.669 ServerApp] 
    
    To access the server, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/jpserver-1-open.html
    Or copy and paste one of these URLs:
        http://7085aba9d4db:8888/lab?token=6379a29161b1919cf8af1beb5de6798ac7eed0ac57bd95db
     or http://127.0.0.1:8888/lab?token=6379a29161b1919cf8af1beb5de6798ac7eed0ac57bd95db

```

``` console
$ finales server start --ip 0.0.0.0
```


## How-to add a new capability

## How-to add a new tenant

## How-to submit a request