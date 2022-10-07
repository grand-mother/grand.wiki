# MacOS configuration to enable graphics of Docker of linux image

* [XQuartz](https://www.xquartz.org/) installation
* restart computer
* install Docker with your CPU version
* in docker application  select setting/preferences add more memory
* restart docker
* xhost +
* retrieve your <IP> address with : 
```
ifconfig en0
```

* add this option at docker run
```
-e DISPLAY=<IP>:0
```
 

# Reference 

Watch this [video](https://www.youtube.com/watch?v=cNDR6Z24KLM) 
