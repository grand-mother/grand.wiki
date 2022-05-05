We present here the basic concept and command/options to use Docker for GRANDLIB, we need:
* Some Docker concepts 
* Retrieve a GRANDLIB Docker image
* Run a GRANDLIB container
* Re-used a container
* Enable graphics to plot figure for example
* Some clean commands


Docker images and containers
===========================

Docker is a solution of [virtualization](https://en.wikipedia.org/wiki/OS-level_virtualization) which has the particularity of being available on the 3 most used operating systems (Linux, Windows, MacOS), which makes it a simple solution for a large distributing applications and software libraries

Reference
---------

* [Wiki](https://en.wikipedia.org/wiki/Docker_(software))
* [Docker CLI](https://docs.docker.com/engine/reference/commandline/cli/)


Installation
-----------

Follow the installation procedure given by [Docker documentation](https://docs.docker.com/engine/install/) for different OS.


Images
------

A Docker image is a read-only template used to build containers. Images are used to store and ship applications/libraries.

### Naming convention and ID

The docker image is defined by a name and a tag, so the 'complete name' of Docker image is:
```
<name image>:<tag>
```
When ```<tag>``` isn't specified the default value is 
```
latest
```

A docker image can be also defined by a ID, and different 'complete name' of Docker image can have the same ID, see example below with tag 'latest' and '0.1' for name 'jcolley/grandlib_eclipse'.

### List of docker images on my computer

Given by
```
docker image ls
```

Example of response
```
REPOSITORY                 TAG                   IMAGE ID       CREATED        SIZE
jcolley/grandlib_eclipse   0.1                   159bfcba4463   2 weeks ago    3.11GB
jcolley/grandlib_eclipse   latest                159bfcba4463   2 weeks ago    3.11GB
grandlib_eclipse           latest                539braba7865   2 weeks ago    3.45GB
```

Containers
----------

A container is created from Docker image and a set of parameters. A container is a runnable instance of an Docker image. You can have you multiple containers from the same image. A container has his own storage space in read/write mode, which allows it to evolve, to specialize in relation to the original image. 

### Naming convention

Containers isn't versioned and has a 'simple' name. You can choice it at creation else docker create it for you with random words.

### List of docker containers on my computer

Given by
```
docker ps -a 
```

used ```-a``` for all, else return only the running container list 

Example of response
```
CONTAINER ID   IMAGE                  COMMAND                  CREATED        STATUS                   PORTS                                       NAMES
4e565c11b0e0   grandlib_eclipse       "/bin/bash"              2 weeks ago    Exited (0) 2 weeks ago                                               eclipse2
854ff1525f20   grandlib_eclipse       "/bin/bash"              2 weeks ago    Exited (0) 2 weeks ago                                               eclipse
1321207dae88   grandlib_dev_eclipse   "/bin/bash"              2 weeks ago    Exited (0) 2 weeks ago                                               eclipse_gd
e6e93e602f5a   sonarqube:lts          "bin/run.sh bin/sona…"   4 months ago   Up 4 seconds             0.0.0.0:9000->9000/tcp, :::9000->9000/tcp   sonarqube
```

### Run/start a container from image

You can create and execute a container directly with [docker run](https://docs.docker.com/engine/reference/run/) command
```
docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
```

else you must use two commands
* [docker create](https://docs.docker.com/engine/reference/commandline/create/)
* [docker start](https://docs.docker.com/engine/reference/commandline/start/)

Pull a GRANDLIB image from DockerHub
==================================

Find in [GRANDLIB dockerhub](https://hub.docker.com/u/jcolley) different docker images:
* grandlib_dev : contents GRANDLIB environment  without sources
* grandlib_release : contents GRANDLIB environment and an 'official' version of GRANDLIB ready to use
* grandlib_eclipse : like grandlib_dev with eclipse installed
* grandlib_ci : contents GRANDLIB environment and tools to do continuous integration with GitHub Action


No configuration is required to retrieve an image. The command to retrieve an image is recalled for [each tag](https://hub.docker.com/r/jcolley/grandlib_release/tags), you can copy and paste it into your terminal, example:

```
docker pull jcolley/grandlib_release:latest
```


Interactive session with GRANDLIB container
=======================================

By default , GRANDLIB image start with shell bash, so just ```-it``` option

```
jcolley:~$ docker run -it jcolley/grandlib_eclipse
root@b9f1a9f0f700:/home# pwd
/home
root@b9f1a9f0f700:/home# exit
jcolley:~$ 
```

The default working directory is ```/home```. A another way to exit container is crtl+d

Link a local directory in your containers
===========================================

You can link a local directory in your containers with option -v (for volume). 
Example where:
1. I created a file in local directory

```
jcolley$ touch newfile.txt
jcolley$ ls -l
total 12
drwxr-xr-x 16 jcolley informatique 4096 févr.  3 16:45 grand
-rw-r--r--  1 jcolley informatique    0 févr. 21 15:53 newfile.txt
```
2. create a container with option ```-v `pwd`:/home/colley``` to link current directory to /home/colley in container and retrieve it in container
```
jcolley$ docker run -it --rm -v `pwd`:/home/colley jcolley/grandlib_release
root@98b14f2a68c9:/home# cd /home/colley
root@98b14f2a68c9:/home/colley# ls -l
total 12
drwxr-xr-x 16 20748 200 4096 Feb  3 15:45 grand
-rw-r--r--  1 20748 200    0 Feb 21 14:53 newfile.txt
```
**Note**:

```--rm``` option delete container at exit, else you created different container for each ```docker run``` command and add it to container list with status "Exited".

3. create  a file in container in the directory linked
4. exit docker
```
root@98b14f2a68c9:/home/colley# touch new_file_from_container.txt
root@98b14f2a68c9:/home/colley# ls -l
total 20
drwxr-xr-x 16 20748  200 4096 Feb  3 15:45 grand
-rw-r--r--  1 root  root    0 Feb 21 14:53 new_file_from_container.txt
-rw-r--r--  1 20748  200    0 Feb 21 14:53 newfile.txt
root@98b14f2a68c9:/home/colley# exit
```
5. check if file created under existed
```
jcolley$ ls -l
total 20
drwxr-xr-x 16 jcolley informatique 4096 févr.  3 16:45 grand
-rw-r--r--  1 root    root            0 févr. 21 15:53 new_file_from_container.txt
-rw-r--r--  1 jcolley informatique    0 févr. 21 15:53 newfile.txt
```

**Note**:

The file created under container has **root owner** !

Re-used a container
=================

Instead to create and delete (with --rm option) your container each time, you can reused the instance of container with command ```docker start```

1. Create a container with option ```--name release_grand``` instead ```--rm```
2. Create in container storage space, like /home a file
3. Exit container
```
jcolley$ docker run -it --name release_grand -v `pwd`:/home/colley jcolley/grandlib_release
root@34f8924399bd:/home# touch container_release_grand.txt
root@34f8924399bd:/home# ls -l
total 4
drwxr-xr-x 7 20748  200 4096 Feb 21 14:53 colley
-rw-r--r-- 1 root  root    0 Feb 21 15:21 container_release_grand.txt
root@34f8924399bd:/home# exit
exit
```
4. Check if container with name release_grand exists
```
jcolley$ docker ps -a | grep release_grand
CONTAINER ID   IMAGE                      COMMAND                  CREATED          STATUS                                     NAMES
34f8924399bd   jcolley/grandlib_release   "/bin/bash"              51 seconds ago   Exited (0) 11 seconds ago                  release_grand
```
5. Restart it with command ```docker start```
```
jcolley$ docker start -ia release_grand
root@34f8924399bd:/home# ls -l
total 4
drwxr-xr-x 7 20748  200 4096 Feb 21 14:53 colley
-rw-r--r-- 1 root  root    0 Feb 21 15:21 container_release_grand.txt
root@34f8924399bd:/home# exit
```
You retrieve your file. In the same way you can install an application as your favorite IDE and thus customize your container to your needs.

Enable graphics
===============

To enable correctly graphics you can review the following tutorials:
* [Graphic configuration for Docker under Linux](docker_graphics_linux)
* [Graphic configuration for Docker under Windows 10](docker_graphics_windows)
* [Graphic configuration for Docker under MacOS](docker_graphics_macos)



Clean commands
==============

Start to clean containers and after docker images else deletion request is rejected because image is linked with existing container.


Containers
----------

```
docker rm <CONTAINER ID>
```
Images
------


```
docker rmi <IMAGE ID>
```
