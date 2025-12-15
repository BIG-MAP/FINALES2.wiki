# Installation and working environment

## System-wide Installation on a Windows machine

If you plan to clone the FINALES repository from GitHub, you should have git installed on your system or use the installer provided [git-scm.com](https://git-scm.com/install/windows) to install it.
Alternatively, you can also manually download the package as a .zip file from GitHub and extract it on your system.
Furthermore, you will need Python 3 installed. You can download it from [python.org](https://www.python.org/downloads/).

Open a terminal and navigate to the folder containing the repository.
Run `pip install -e ./` or `pip install -e .` to install the package as an editable package, which applies changes to your local clone of the repository. You can also use `pip install ./` or `pip install .` to install it in non-editable mode, which is more advisable for deployment, but not for development.

## Installation in a Docker Container on a Windows machine
Tested with the following selections
- Ubuntu-24.04
- IDE: VSCode
- Windows 11
- Git 2.43.0 (in WSL)

### Preparation of the environment

Providing a generalized way of deploying a service is far from being an easy task, and there is a whole field of work in software engineering dedicated to DevOps.
In order to facilitate the process as much as possible, together with the FINALES code we provide a Dockerfile to set up a containerized environment to run the server.
The relevant `Dockerfile` can be found in the top level of the FINALES repository.

#### WSL
To follow this appoach, you will need WSL installed on your system.
WSL per default is delivered with your Windows system.
Do not try to install the WSL from the Windows menu list directly!
Open a terminal and enter the following commands to install it.

Install WSL:
```
user@computer$ wsl.exe --install
```
List all available Linux distributions with
```
user@computer$ wsl --list --online
```
and choose the distribution you would like to install.
Install the distribution using the command:
```
user@computer$ wsl.exe --install <distribution_name>
```

To start WSL for the further steps described in this user guide, enter "WSL" in the search bar of your Windows machine and click on the WSL program.
This opens a WSL terminal, which will be used for all further steps in this guide.

#### Setup of the Linux environment in WSL
_All of the commands given in the rest of this guide refer to the Debian, Ubuntu and OpenSuse distributions and were tested with the Ubuntu-24.04 distribution. If you use another Linux distribution, refer to the respective documentation of the distribution to find the equivalent commands._

##### Git

Install Git using the commands
```
user@computer$ sudo apt update
user@computer$ sudo apt-get install git
```

##### Docker

In order to run FINALES in a Docker container, you will also need to install Docker in your WSL environment.
Follow the instructions in the [dockerdocs](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) for your distribution.

#### VSCode (optional)
Install VSCode by following the instructions given on [code.visualstudio.com](https://code.visualstudio.com/download).

##### VSCode extensions
_This section is only relevant if you are using VSCode as your IDE._

You will at least need to install the following extensions to run WSL, Docker and VSCode together:
- WSL (by Microsoft)
- DevContainers (by Microsoft)

All of these extensions can be installed from the `Extensions` tab in VSCode.

### Set up the Docker container

1. Clone the FINALES repository

    Create a directory for your FINALES project
    ```
    user@computer$ mkdir <your_directory_name>
    ```
    Change into your new directory and clone the (main branch of the) [FINALES repository](https://github.com/BIG-MAP/FINALES2) into this directory
    ```
    user@computer$ git clone git@github.com:BIG-MAP/FINALES2.git
    ```

1. Change to the top level of the cloned directory.

1. Open the Dockerfile and change line 8 from `RUN conda install \` to `RUN pip3 install \` and save it.

1. Build the docker image:
    ``` console
    user@computer$ docker build -t finales:v0.1 .
    ```

    Note that here we are assigning it a name `finales:v0.1`, but you can change that as long as you are consistent with that in the other commands and the `docker-compose.yml`.
    You should be able to see the new image by running:

    ``` console
    user@computer$ docker images
    REPOSITORY                       TAG         IMAGE ID       CREATED         SIZE
    finales:v0.1                    latest      85fb8f04d4d0   22 hours ago    1.52GB
    <none>                           <none>      3e400e580953   23 hours ago    1.18GB
    <none>                           <none>      62f0f7822bad   4 days ago      2.57GB
    ```

1. Change the directory to the directory where the `docker-compose.yml` is located. Per default this is `.docker/`.

1. Run `docker volume create finales_data`

1. Run `docker compose up`

1. You can top your container using `CTRL + C`. After the first start and stop cycle, the container can be restarted using the command `docker start <container name>` and stopped again using `docker stop <container name>`.
If you are unsure about the name of your container, execute `docker ps -a` to see a list of all your containers.

<!-- Now you need to start the container.
    The first time you do this, you will need to provide all the necessary configurations that you want it to have.
    For the following example we will want to...
    - Give a recognizable name for the container (`finales_container`)
    - Expose the ports 8888 and 13371 inside the container (the first for the jupyterlab interface, the second for the fast-api server).
    - Set up the environment variable for using the bash shell

    Here is the command to do all that:

    ``` console
    user@computer$ docker run --name finales_container -p 8888:8888 -p 13371:13371 --env SHELL="/bin/bash" finales_image
    ``` -->

    You can see the container was launched correctly and it started the jupyterlab interface.
    You can access it by copy-pasting the web link in your browser (`http://127.0.0.1:8888/lab?token=...`).
    Note that this terminal will now be blocked by the container until you press `CTRL+C` (which will stop the container).
    But if you open a different terminal you should be able to see the container running as well:

    ``` console
    user@computer$ docker ps
    CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                  PORTS                                              NAMES
    c7f4415cd603   finales_image          "jupyter-lab --ip=0.…"   12 minutes ago   Up 7 seconds            0.0.0.0:8888->8888/tcp, 0.0.0.0:13371->13371/tcp   finales_container
    ```

    If you need to stop the container (using `Ctrl+C`), you can later start it again with the `docker start` command.

    ``` console
    user@computer$ docker start finales_container
    ```

1. Check if your docker container is running by executing
    ```
    user@computer$ docker ps
    ```
    This command shows you a list of all containers currently running on your system.
    Check if the name of your Docker contianer (default: `finales_container`) is in the list.

## Acknowledgements

This project has received funding from the European Union’s [Horizon 2020 research and innovation programme](https://ec.europa.eu/programmes/horizon2020/en) under grant agreement [No 957189](https://cordis.europa.eu/project/id/957189).