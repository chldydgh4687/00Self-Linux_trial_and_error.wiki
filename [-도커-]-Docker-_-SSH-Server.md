<center><img src="https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/Docker/docker-logo.png" width="500">  

## Abstraction
- 가상화 머신과는 다른 컨테이너 기반 반가상화 오픈소스 플랫폼, 대표적인 LXC 기술을 사용해서 libcontainer 이라는 기술을 사용하고, 추후 runC 기술에 합쳐졌다. 이러한 도커는 이미지를 통하여 저장하는 방식을 취하며, 저장하는 방식 또한 layer라는 개념을 통하여 계속해서 이미지를 처음부터 덮어쓰는 번복된 작업을 하지않고 저장을 한다. 이미지는 docker 허브를 통해 올리고, 내려받기(배포)가 가능하다. 이런 식으로 편리하게, SQL, SERVER, tensorflow, python, SSH 등을 통해 서버 구축이 가능하다. 따라서 연구실에서는 SSH 서버를 이용하여 Container 안에서 놀고 실수나 돌이킬 수 없는 오류를 범했을 경우 운영체제를 다시 밀어야되는 경우가 없도록 한다.

---

## 서버 구성 단계(시험 단계)
<center><img src="https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/Docker/%EB%8F%84%EC%BB%A4%EC%84%9C%EB%B2%84.PNG?raw=true?raw=true" width="1000">
  
- 기존의 18.04(cuda가 설치된 서버)를 이미지화 시킨 상태를 HUB에 원본으로 올린다.
- 이를 이용해서 복제 USER 용 컨테이너를 준다.
- 기존의 서버에 SSH를 설치하여 유저를 분배한다.
- 유저를 분배한 후에 유저는 자기가 쓰는 CUDA가 복사된 CONTAINER에서 논다.
- 원본은 고정으로 두고 완료한 프로젝트는 HUB에 올리고 필요할 때마다 꺼내 쓴다. 
(백업방식이 가능한데 이를 바탕으로 레이어를 통하여 덮어쓰는 방법은 해봐야됨)
- 잘못된 컨테이너는 지우고 다시 원본 이미지를 받아 꺼내 사용한다.
## - 컨테이너에서 cuda 설정이 아나콘다 lib 으로 되어있고, 설치된 아나콘다로 이동하지 못해서 문제가 생김.(보류) 
---
  
## 서버를 위한 OS 복제

1. 서버 이미지화 시키기
```
$ sudo su
# tar --numeric-owner --exclude=/proc --exclude=/sys -cvf test-ubuntu.tar /
```
2. docker 서버로 tar 파일을 복사 후 docker에 import
```
# cat test-ubuntu.tar | docker import - test-ubuntu test-ubuntu
```
  
3. import 정상 확인
```
# docker run -i -t test-ubuntu cat /etc/os-release
```
---

## Reference

link : [https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html](https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html)