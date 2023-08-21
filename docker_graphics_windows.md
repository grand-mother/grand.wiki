# Warning

Possible conflict between VirtualBox and Docker installation requiring WLS package version 2.

See relative [post](https://github.com/MicrosoftDocs/WSL/issues/798) 

# Windows configuration to enble graphics of Docker of linux image

## Installation of X server on Windows : VcXsrv

Use [chocolatey](https://chocolatey.org) to install VcXsrv
```
choco install vcxsrv
```

## Procedure for each session

Run Xlaunch from the start menu, select:
* Multiple windows
* Start no client
* extra settings, select
  
![3eh1lry7125modpdj6a2](https://user-images.githubusercontent.com/6067228/163581952-48950a7e-e7d0-41a6-9190-3380362f7e37.png)

Save 3 times configuration under
*  appdata\Xming
*  userprofile\Desktop
*  userprofile

Create environment variable:

```
set-variable -name DISPLAY -value <Your IP address>:0.0
```

Option to add for docker run:

```
-e DISPLAY=$DISPLAY
```

## Check

```
python -m tkinter
```

Reference
=========

From [Robin Kretzschmar's tuto](https://dev.to/darksmile92/run-gui-app-in-linux-docker-container-on-windows-host-4kde) thank to him.
