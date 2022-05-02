Constraints to use GRANDLIB
===========================
[ROOT library](https://root.cern/install) is used as format for input/ouput data. GRANDLIB provides a python binding of [GULL](https://github.com/niess/gull) et [TURTLE](https://github.com/niess/turtle) from C language, but proper installation is not guaranteed on all operating systems . So to prevent any problem installing these three libraries we provide an docker image where ROOT is installed and the compilation of GULL and TURTLE is correct. GRANDLIB docker images are built from Ubuntu 20.04 with ROOT given by official [rootprojet](https://hub.docker.com/r/rootproject/root/tags?page=1&name=ubuntu).


Users
=====

Use a GRANDLIB release
----------------------

You can use GRANDLIB release in Docker image, available on [DockerHub grandlib](https://hub.docker.com/r/jcolley/grandlib_release). A basic tutorial to use [docker for GRANDLIB](docker_quickstart) is available.
To enable correctly graphics you can review the following tutorials:
* [Graphic configuration for Docker under Linux](docker_graphics_linux)
* [Graphic configuration for Docker under Windows 10](docker_graphics_windows)
* [Graphic configuration for Docker under MacOS](docker_graphics_macos)


A specific documentation for GRANDLIB users is available [here](https://grand-mother.github.io/grand-docs/).

Use a GRANDLIB release in computing center
-----------------------------

For production in computer center, most of them use [Singularity](https://sylabs.io/guides/latest/user-guide/) instead Docker. So you can create from Docker image a Singularity image with this command:
```
singularity build grandlib_release.sif docker://jcolley/grandlib_release
```

You can find an example of Singularity use with batch system in [CCIN2P3 documentation](https://doc.cc.in2p3.fr/en/Software/software/singularity.html#submitting-a-job-into-a-container).


Developers
===========

Minimal configuration for git/github
-------------------

* How define your token github for continuous integration (CI)

The github tokens can be generated with different rights, you must select **workflow** in (setting/developer setting (last line left column)/Personal access tokens/generate new token). 

![token_SQ](https://user-images.githubusercontent.com/6067228/163419220-0f3db7e6-2886-4432-8241-10b0569da626.png)

**Otherwise the CI isn't executed, quality report isn't generated and isn't sent to SonarQube server.**

* How define user and mail in your commit and push

You must define the email associated with your git account before pushing. In the root git package, write these git commands
```
$ git config --local user.email <mail defined in github>
$ git config --local user.name <user name defined in github>
```
If you have only one git account, you can use `--global` option instead `--local`.


Development environment
-----------------------

A docker image with [GRANDLIB environment](https://hub.docker.com/r/jcolley/grandlib_dev/tags) is available without source of GRANDLIB. You can clone GRANDLIB package inside container or outside and add a link between container/local direction with option ```-v``` to access to your data or sources, see basic tutorial to use [docker for GRANDLIB](docker_quickstart).


Integrated Development Environment and Docker
--------------

### Eclipse

See dedicated page to use [Eclipse to develop GRANDLIB](docker-eclipse)

### PyCharm

With professional version, you can use docker image as environment definition, see readme of [grandlib_dev](https://hub.docker.com/r/jcolley/grandlib_dev)

### VScode

to do

Code quality
------------

The quality of the code is applicable in priority on the new development.

### Quality tools

Quality tools are available in package in quality directory:
* [pylint](https://pylint.pycqa.org/en/latest/) (static analysis, python rule and PEP8)
* [coverage.py](https://coverage.readthedocs.io/en/stable/) (dynamic analysis of code from test case)
* [mypy](http://mypy-lang.org/) (static analysis for optional typing)
* [black](https://black.readthedocs.io/en/stable/) (code formatter)

see [readme.md](https://github.com/grand-mother/grand/blob/master/quality/readme.md). In Docker image quality tools are already installed.

### SonarQube and continuous integration

All developers have a personal project in [GRAND SonarQube server](https://sonarqube.grand.in2p3.fr/sessions/new?return_to=%2F) associated to last branch pushed on github to improve the code quality of its own development.

![CI_GRAND](https://user-images.githubusercontent.com/6067228/163416711-b722be65-5ae6-4e0e-97ad-5e00581fd106.png)

### Quality gates

4 levels are defined (low, medium, hight, prod), the difference are mainly on number of pylint issues threshold. You can see quality gate definition on [GRAND Quality Gate page](https://sonarqube.grand.in2p3.fr/quality_gates/show/AX53mdthE33IDDnjQoEs), the actual quality gate applied is tagged **DEFAULT**.

Application Program Interface (API) documentation
-----------------------------------------

Actually, you can generate API documentation with Doxygen. 

### Create Doxygen documentation

Doxygen is installed in docker image, so just do 
```
make
```
inside container in directory 
```
grand/docs/apidoc-only/doxygen-rtd
```
of grand git package, HTML result in 
```
grand/docs/apidoc-only/doxygen-rtd/html
```
open it with your local web navigator, used ```-v``` option of ```docker run``` to share a local directory.

### Doxygen syntax

* [Reference Doxygen syntax](https://www.doxygen.nl/manual/commands.html)

* **Warning**: for python add **!** after the open characters of the docstring to enable Doxygen parser
```
"""!
"""
```

### Convention for the parameters
```
@param name_param (type): <[Unit]> short parameter description
```

Example
```
@param fr_max (float): [Hz] The maximal frequency of the bandpass filter
```

### Templates of modules already Doxygen documented

* [manage_log](https://github.com/grand-mother/grand/blob/master/grand/manage_log.py)
* [signal_processing](https://github.com/grand-mother/grand/blob/master/grand/extras/signal_processing.py)


Development cycle proposal
-----------------

Naming/use convention git branch:
* master : last stable version used for release, protected branch developer can't commit directly
* dev : most stable branch with new features foo_feat incomming
* dev_foo_feat : developer branch in charge of development of new feature foo_feat

For each new feature:
* Create a git branch from dev branch
* Develop feature in this branch
* Develop test associated to the feature
* Apply code formatter black
* Check code quality with local tools and SonarQube server
* Update your branch with current dev branch and solve conflict
* Create a Pull Request in GitHub
* Code review and check by other developer before merging in dev branch

Bug:
* Each bug must be identified by a issue in GitHub with clean explanation to reproduce it 
* Solve bug "foo" in dedicaded branch dev_bug_foo
* Follow same development cycle as feature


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
