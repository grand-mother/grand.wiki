Reference
=========

* https://medium.com/@SaravSun/running-gui-applications-inside-docker-containers-83d65c0db110
* https://leimao.github.io/blog/Docker-Container-GUI-Display/

Used this option with docker run: 
```
xhost +
docker run -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix
```