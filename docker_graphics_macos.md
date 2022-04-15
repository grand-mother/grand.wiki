# MacOS configuration to enable graphics of Docker of linux image

* [XQuartz](https://www.xquartz.org/) installation
* restart computer
* Install Docker with your CPU version
* In docker/setting/preferences add more memory
* restart docker
* retrieve your <IP> address with : 
```
ifconfig en0
```

* Option for docker run
```
-e DISPLAY=<IP>:0
```
 

# Reference 

Watch this [video](https://www.youtube.com/watch?v=cNDR6Z24KLM) 


