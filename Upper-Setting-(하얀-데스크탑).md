# 윈도우 세팅(우분투 듀얼부팅)
## 설치 소프트웨어 이름 및 버전
* 우분투와 멀티부팅으로 컴퓨터 부팅시 선택하도록 되어있습니다.(이로인해 부팅속도가 조금 느립니다.)
* Window 10
* Python 3.6.4 (설치 경로: ```C:/python36```)
* git 2.16.1
* Sublime Text (간단한 .py 파일 읽기 및 수정용)
* PyCharm Professional (heven 프로젝트 관리용)
* CUDA Toolkit 9.0 (9.1 버전 받으면 tensorflow-gpu 호환 문제 발생)
* cuDNN 7.0.4
* Tensorflow-gpu

## 참고 링크
[CUDA Toolkit 9.1 Download](https://developer.nvidia.com/cuda-downloads?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork)

[Installing cuDNN on Windows](http://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html#install-windows)

# 우분투 세팅(윈도우 듀얼부팅)
* 계정 로그인: 자율차0518
* root: 0518
## 설치 소프트웨어 이름 및 버전
* Ubuntu 16.?
* CUDA 9.?
* python3.6 (heven 프로젝트 빌드용)

(추가 요망)
## 참고 링크
[Ubuntu 16 Nvidia 그래픽카드 드라이버 설치](gusrb.tistory.com/10)

[How to install Tensorflow GPU with CUDA Toolkit 9.1 and cuDNN 7.0.5 for Python 3 on Ubuntu 16.04-64bit](http://www.python36.com/install-tensorflow141-gpu/)

[pycuda 설치 방법](http://dogfoottech.tistory.com/172)

## 설치 시 유의 사항
### Nvidia 그래픽 카드 드라이버와 lightdm 충돌 문제
1. 원인: nvidia 홈페이지에서 받는 ```.run``` 파일이 충돌 문제가 있는 듯 하다.
2. 증상: 우분투 무한 로그인
#### 해결 방안
All Settings - Software & Updates - Additinal Drivers - Using NVIDIA... 선택 후 Apply Changes, 다 설치 되면 재부팅

### pip로 pycuda 설치 중, 어떤 에러 코드에서 'pip로 numpy 설치하기' 가 해결 방안으로 작용했으나 에러 코드는 기억이 나지 않음