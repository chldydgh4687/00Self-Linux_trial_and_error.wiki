# 도커

## Abstraction
- 가상화 머신과는 다른 컨테이너 기반 반가상화 오픈소스 플랫폼, 대표적인 LXC 기술을 사용해서 libcontainer 이라는 기술을 사용하고, 추후 runC 기술에 합쳐졌다. 이러한 도커는 이미지를 통하여 저장하는 방식을 취하며, 저장하는 방식 또한 layer라는 개념을 통하여 계속해서 이미지를 처음부터 덮어쓰는 번복된 작업을 하지않고 저장을 한다. 이미지는 docker 허브를 통해 올리고, 내려받기(배포)가 가능하다. 이런 식으로 편리하게, SQL, SERVER, tensorflow, python, SSH 등을 통해 서버 구축이 가능하다.   

## 서버 구성
-  ![](https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/Docker/docker.jpg?raw=true){: width="300" height="150"}