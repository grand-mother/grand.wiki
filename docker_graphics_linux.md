h1. Docker option to enable graphic on linux

Tested on :
* ubuntu 20.04

```
--env="DISPLAY" --volume="$HOME/.Xauthority:/root/.Xauthority:rw"
```

Other method:

```
xhost +
docker run -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix
```

h1 Reference

* https://medium.com/@SaravSun/running-gui-applications-inside-docker-containers-83d65c0db110
* https://leimao.github.io/blog/Docker-Container-GUI-Display/

