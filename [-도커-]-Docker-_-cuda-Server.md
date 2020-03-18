<center><img src="https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/Docker/docker-logo.png" width="500">  

## Abstraction
- 가상화 머신과는 다른 컨테이너 기반 반가상화 오픈소스 플랫폼, 대표적인 LXC 기술을 사용해서 libcontainer 이라는 기술을 사용하고, 추후 runC 기술에 합쳐졌다. 이러한 도커는 이미지를 통하여 저장하는 방식을 취하며, 저장하는 방식 또한 layer라는 개념을 통하여 계속해서 이미지를 처음부터 덮어쓰는 번복된 작업을 하지않고 저장을 한다. 이미지는 docker 허브를 통해 올리고, 내려받기(배포)가 가능하다. 이런 식으로 편리하게, SQL, SERVER, tensorflow, python, SSH 등을 통해 서버 구축이 가능하다. 따라서 ubuntu, cuda, python 버전에 따른 다양한 코드와 네트워크를 다르게 다운받아야하는 어려움을 없애기위해 이용되고 있다.
---
## [deepo](http://ufoym.com/deepo/) 
docker_hub_link : [https://hub.docker.com/r/ufoym/deepo/tags?page=1](https://hub.docker.com/r/ufoym/deepo/tags?page=1)
- 위의 어려움으로 인해서 이러한 서버들을 만들지않고도 MIT에서 여러가지 버전들을 dockerhub를 통해 제공하고있다.  
( 서버 만드는데 헤매고있던 저한테 알려주신 세종대학교 최유경 교수님께 감사를 표합니다. )
---
## How to use deepo

---

## Reference

link : [https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)