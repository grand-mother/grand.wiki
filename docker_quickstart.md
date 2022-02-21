We present here the basic concept and command to use Docker for GRANDLIB.




Docker images and containers
===========================

[Wiki reference]()

Docker is a solution of [virtualization](https://en.wikipedia.org/wiki/OS-level_virtualization) which has the particularity of being available on the 3 most used operating systems (Linux, Windows, MacOS), which makes it a simple solution for a large distributing applications and software libraries

Installation
-----------

Follow the installation procedure given by [Docker documentation](https://docs.docker.com/engine/install/) for different OS. Namming convention of docker image: 
```
<name image>:<tag>
```

When <tag> isn't specified the default value is 
```
latest
```


Images
------

A Docker image is a read-only template used to build containers. Images are used to store and ship applications.

Containers
----------

A container is created from Docker image and a set of parameters. You can have you multiple containers from the same image. A container has his own storage space in read/write mode, which allows it to evolve, to specialize in relation to the original image. 


Pull a GRANDLIB image from DockerHub
==================================

You can find [here](https://hub.docker.com/) different docker image of GRANDLIB.  No configuration is required to retrieve an image. The command to retrieve an image is recalled for [each tag](https://hub.docker.com/r/jcolley/grandlib_release/tags), you can copy and paste it into your terminal

```
```


Interactive session with GRANDLIB container
=======================================


Link a local directory with your containers
===========================================

Re-used a container
=================


Clean commands
==============

Images
------


Containers
----------
