# Warning

Possible conflict between VirtualBox and Docker installation requiring WLS package version 2.

See relative [post](https://github.com/MicrosoftDocs/WSL/issues/798) 

# Windows configuration to enble graphics of Docker of linux image

* Installation of X server on Windows : VcXsrv

Use [chocolatey](https://chocolatey.org) to install VcXsrv
```
choco install vcxsrv
```

Run Xlaunch from the start menu, select:
* Multiple windows
* Start no client
* extra settings, select
  
![3eh1lry7125modpdj6a2](https://user-images.githubusercontent.com/6067228/163581952-48950a7e-e7d0-41a6-9190-3380362f7e37.png)

Save configuration 


Reference
=========

From this [tuto windows](https://dev.to/darksmile92/run-gui-app-in-linux-docker-container-on-windows-host-4kde) we can enable graphics from docker display. 

Additionnal explanations
========================

to do