Constraints to use GRANDLIB
===========================
[ROOT library](https://root.cern/install) is used as format for input/ouput data. GRANDLIB provides a binding of [GULL](https://github.com/niess/gull) et [TURTLE](https://github.com/niess/turtle) from C language, but proper installation is not guaranteed on all operating systems . So to prevent any problem installing these three libraries we provide an ubuntu docker image where ROOT is installed and the compilation of GULL and TURTLE is correct.


Users
=====

You can use GRANDLIB release in Docker image, available on [DockerHub grandlib](https://hub.docker.com/r/jcolley/grandlib_release). To enable correctly graphics you can the follow tutorial configuration:
* [Graphic configuration for Docker under Linux](/docker/graphics_linux)
* [Graphic configuration for Docker under Windows 10](/docker/graphics_windows)
* [Graphic configuration for Docker under MacOS](/docker/graphics_macos)


For production in data center, you can create from docker image a singularity image with this command:
```
singularity build grandlib_release.sif docker://jcolley/grandlib_release
```

A specific documentation for users is available [here](https://grand-mother.github.io/grand-docs/).

Developers
===========

Development environment
-----------------------


Administrators
==============

Code quality tools
------------------

SonarQube configuration
-----------------------

Continuous integration
----------------------

Docker images generation and repository
---------------------------------------
