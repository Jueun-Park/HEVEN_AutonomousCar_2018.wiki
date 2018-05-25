# 우리가 쓸 기술
* 인공 신경망 알고리즘: CNN
* 프레임워크: 텐서플로우
## 프레임워크 설치 과정
텐서플로우 홈페이지 참조
## 참고 링크
[텐서플로우 원하는 이미지 학습을 위한 데이터셋 만들기](http://gusrb.tistory.com/12)

[텐서플로우 기반 딥러닝 훈련 모델 파일 저장, 로딩 및 재활용](http://daddynkidsmakers.blogspot.kr/2017/06/blog-post_27.html)

[tensorflow - mnist 학습 결과 저장하고, 로딩해서 예측하기](http://blog.naver.com/PostView.nhn?blogId=sogangori&logNo=220698440350)
***
# 표지판 종류 분류 알고리즘
(작성자: 김성우)
## Dateset 구현
현재 한국 표지판에 대한 오픈소서 데이터가 존재하고 있지 않기 때문에 데이터 셋을 직접 구현해야만 하였다. 표지판의 데이터 같은 경우에는 모양이 물체에 특징에 따라 변동되는 것이 아니라 일정하기 때문에 데이터 셋의 양을 다른 데이터에 비해 적게 두었다. Dataset을 구현한 방법은 다음과 같다. 
1. 원본 이미지의 조도를 1에서 100까지 나누어서 100개의 이미지로 추출을 하였다.

![데이터 셋으로 변환](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/1%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%85%8B%EC%9C%BC%EB%A1%9C%20%EB%B3%80%ED%99%98.jpg)

2. 그 다음에는 조도가 변경된 100개의 이미지를 갖고 Keras의 ImageDataGenerator()함수를 이용하여 데이터셋 형태로 변환 시켜주었다.

![조도 별 이미지 추출](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/2%EC%A1%B0%EB%8F%84%20%EB%B3%84%20%EC%9D%B4%EB%AF%B8%EC%A7%80%20%EC%B6%94%EC%B6%9C.jpg)

## 표지판 분류
표지판 분류는 현재 Tensorflow CNN(Convolution Neural Network)의 Deep Conv Net을 이용하여서 답러닝 모델을 만들 예정이다. CNN을 만드는 절차는 한 이미지를 픽셀의 개수만큼 분할하여서 한 픽셀당 ReLU라는 수식을 이용하여서 하나의 값을 추출하게 한다. 여기서 ReLU는 확률에서 사용하는 Linear Regression 기반으로 일종의 패턴을 분석하는 것이다. 이러한 방법으로 한 세트의 이미지의 ReLU 프로세스를 거치면 한번의 convolution이 완성된다. 이러한 convolution을 유한번 반복하면 일종의 패턴이 나오고 Tensowflow는 그 인식된 패턴으로 분류하여서 자신이 input한 데이터가 무엇인지 인지할 수 있게 된다. 

## 참고문헌
[These notes accompany the Stanford CS class CS231n: Convolutional Neural Networks for Visual Recognition.](http://cs231n.github.io/)

[Identifying Traffic Signs with Deep Learning](https://towardsdatascience.com/identifying-traffic-signs-with-deep-learning-5151eece09cb)

***
# Machine Learning (ML)
## 개념
[머신 러닝 알고리즘 분류(외부 링크)](http://solarisailab.com/archives/1785)

* 기존 프로그래밍

    input에 따른 output을 적절히 만들어내는 규칙을 사람이 직접 생성

* 머신 러닝

    input과 output 사이의 관계 규칙을 기계(컴퓨터)가 직접 생성

![머신 러닝의 개념](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/ML(By%20JongWuk%20Lee).jpg)

[그림. 머신 러닝의 개념 (from prof.Jongwuk Lee)]
### 1. Supervised Learning
지도 학습 - 문제와 답을 알려주고 그 관계를 추론하는 것
#### 1.1 Classification
라벨이 붙은 class를 분류

#### 1.2 Regression
변수들 사이의 관계를 추론

### 2. Unsupervised Learning
비지도 학습 - 문제의 답을 알려주지 않고 문제들끼리의 관계를 추론하게 하는 것
#### 2.1 Clustering
비슷한 종류의 데이터를 클러스터로 구분, 컴퓨터에게는 데이터와 클러스터의 개수만을 알려준다

### 3. Reinforcement Learning
강화 학습 - 어떤 환경에서 어떤 행동을 취했을 때 보상을 주어서 그 보상이 최대가 되는 방향으로 행동을 학습

![머신 러닝의 종류](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/ML(By%20JongWuk%20Lee)2.jpg)

[그림. 머신 러닝의 종류 (from prof.Jongwuk Lee)]
### *ML과 DL
Deep Learning(DL)은 ML의 방법론 중 하나로, ML에 사용되는 인공 신경망을 하나의 Layer만 이용하는 것이 아닌 다중 Layer를 이용해 deep하게 들어가는 머신 러닝을 진행하는 것이 특징이다.

# 인공 신경망 알고리즘
## CNN
Convolution Neural Network

행렬 연산 기반, 이미지 처리에 높은 학습률 보임
## RNN
Recurrent Neural Network

시간을 고려한 학습, 음성 처리에 높은 학습률 보임
## YOLO
You Only Look Once

실시간 영상 처리에 특화, 처리가 빠르나 작은 이미지 등에 낮은 정확도
# 프레임워크
## Tensorflow
텐서플로우

구글, 접근이 쉬움

## PyTorch
파이토치

Torch의 파이썬 버전, 텐서플로우보다 연산이 빠르다