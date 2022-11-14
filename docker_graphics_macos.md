# MacOS configuration to enable graphics of Docker of linux image

* [XQuartz](https://www.xquartz.org/) installation
* restart computer
* install Docker with your CPU version
* in docker application  select setting/preferences add more memory
* restart docker application
* retrieve your <IP> address with : 
```
ifconfig en0
```
and after 
```bash
xhost +
```
or 
```bash
xhost <IP>
```
* add this option to docker run command
```
-e DISPLAY=<IP>:0
```
 

# Reference 

Watch this [video](https://www.youtube.com/watch?v=cNDR6Z24KLM) 
