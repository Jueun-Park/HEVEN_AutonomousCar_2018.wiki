# 우리가 쓸 기술
* 인공 신경망 알고리즘: CNN
* 프레임워크: 텐서플로우(일단은. 변경 가능)
## 프레임워크 설치 과정
텐서플로우 홈페이지 참조
## 참고 링크
[텐서플로우 원하는 이미지 학습을 위한 데이터셋 만들기](http://gusrb.tistory.com/12)

[텐서플로우 기반 딥러닝 훈련 모델 파일 저장, 로딩 및 재활용](http://daddynkidsmakers.blogspot.kr/2017/06/blog-post_27.html)

[tensorflow - mnist 학습 결과 저장하고, 로딩해서 예측하기](http://blog.naver.com/PostView.nhn?blogId=sogangori&logNo=220698440350)

# Machine Learning (ML)
## 개념
[머신 러닝 알고리즘 분류(외부 링크)](http://solarisailab.com/archives/1785)

* 기존 프로그래밍

    input에 따른 output을 적절히 만들어내는 규칙을 사람이 직접 생성

* 머신 러닝

    input과 output 사이의 관계 규칙을 기계(컴퓨터)가 직접 생성

![머신 러닝의 개념](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/ML(By%20JongWuk%20Lee).jpg)

[그림. 머신 러닝의 개념]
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

[그림. 머신 러닝의 종류]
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