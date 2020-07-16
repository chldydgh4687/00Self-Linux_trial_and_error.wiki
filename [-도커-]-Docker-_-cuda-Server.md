<center><img src="https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/Docker/docker-logo.png" width="500">  

## Abstraction
- 가상화 머신과는 다른 컨테이너 기반 반가상화 오픈소스 플랫폼, 대표적인 LXC 기술을 사용해서 libcontainer 이라는 기술을 사용하고, 추후 runC 기술에 합쳐졌다. 이러한 도커는 이미지를 통하여 저장하는 방식을 취하며, 저장하는 방식 또한 layer라는 개념을 통하여 계속해서 이미지를 처음부터 덮어쓰는 번복된 작업을 하지않고 저장을 한다. 이미지는 docker 허브를 통해 올리고, 내려받기(배포)가 가능하다. 이런 식으로 편리하게, SQL, SERVER, tensorflow, python, SSH 등을 통해 서버 구축이 가능하다. 따라서 ubuntu, cuda, python 버전에 따른 다양한 코드와 네트워크를 다르게 다운받아야하는 어려움을 없애기위해 이용되고 있다.
---
## deepo
home_link : [http://ufoym.com/deepo/](http://ufoym.com/deepo/)   
docker_hub_link : [https://hub.docker.com/r/ufoym/deepo/tags?page=1](https://hub.docker.com/r/ufoym/deepo/tags?page=1)
- 위의 어려움으로 인해서 이러한 서버들을 만들지않고도 MIT에서 여러가지 버전들을 dockerhub를 통해 제공하고있다.  
( 서버 만드는데 헤매고있던 저한테 알려주신 세종대학교 최유경 교수님께 감사드립니다. )
---
## How to use deepo (linux.ver : 18.04)
ex) 위의 s2vt 예제로 설명한다.
1. deepo를 이용하기 전에 그래픽 cuda를 이용하려면 docker 와 nvidia-docker를 설치해야한다.
- docker 설치
```
$curl -fsSL https://get.docker.com/ | sudo sh

#다음은 sudo docker에 sudo를 붙이지 않고 사용하기위한 권한 명령어이다.
$sudo usermod -aG docker $USER            # 현재 접속중인 사용자에게 권한주기
$sudo usermod -aG docker your-user        # your-user 사용자에게 권한주기
```
- docker 삭제
- link : [https://askubuntu.com/questions/935569/how-to-completely-uninstall-docker](https://askubuntu.com/questions/935569/how-to-completely-uninstall-docker)
```
To completely uninstall Docker:

Step 1

$ dpkg -l | grep -i docker

To identify what installed package you have:

Step 2

$sudo apt-get purge -y docker-engine docker docker.io docker-ce  
$sudo apt-get autoremove -y --purge docker-engine docker docker.io docker-ce  

The above commands will not remove images, containers, volumes, or user created configuration files on your host. If you wish to delete all images, containers, and volumes run the following commands:

$sudo rm -rf /var/lib/docker /etc/docker
$sudo rm /etc/apparmor.d/docker
$sudo groupdel docker
$sudo rm -rf /var/run/docker.sock
```

- nvidia-docker 설치  
- link : [https://github.com/NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker)
```
# Add the package repositories
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```
2. 서버에서 원하는 이미지를 가져온다.  
link : [https://hub.docker.com/r/ufoym/deepo/tags](https://hub.docker.com/r/ufoym/deepo/tags)
```
$docker pull ufoym/deepo:(tags)
$docker pull ufoym/deepo:caffe-py27-cu80
```
  
3. 이미지에 관한 명령어
```
#목록확인
$docker images

#삭제
$docker rmi (images_id)
$docker rmi -f (images_id)
```

4. 컨테이너 실행
```
#보통의 경우
$docker run --name $컨테이너이름 -it (images_id)

#gpu버전의 경우(nvidia-docker)
$docker run --gpus all --name $컨테이너이름 -it (images_id) bash

#해당 컨테이너로 안들어가는 경우 엔터를 눌러본다.
```

5. deepo 컨테이너의 구성 (기준 : caffe-py27-cu80)
- ./usr/local
cuda와 lib 파일이 있음
- ./usr/local/bin
caffe의 학습을 하는 caffe.cpp 파일 

6. 컨테이너 명령어
```
#컨테이너 목록 확인
$docker ps -a          #전체 컨테이너 확인
$docker ps             #실행중인 컨테이너만 확인

#컨테이너 실행
4번 참고

#컨테이너 삭제
$docker rm (container id1), (container id2)    #복수 개 삭제
$docker rm `docker ps -a -q`                   #모두 삭제

#컨테이너 종료(컨테이너에서)
#exit

#종료 후에는 컨테이너 다시 시작 혹은 재실행해야한다.
$docker start (container id)
$docker restart (container id)

#시작 및 재실행이후 컨테이너에 접속.
$docker attach (container id)

```

---

## Reference
link : [http://ufoym.com/deepo](http://ufoym.com/deepo)  
link : [https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)

---

# 리눅스 20.04 LTS 
```
$sudo apt install docker.io
$sudo systemctl enable --now docker
$sudo usermod -aG docker 'username'
$docker --version
```

---

## Reference
link : [https://linuxconfig.org/how-to-install-docker-on-ubuntu-20-04-lts-focal-fossa](https://linuxconfig.org/how-to-install-docker-on-ubuntu-20-04-lts-focal-fossa)  
