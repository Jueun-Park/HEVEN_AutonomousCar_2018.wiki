# 경로생성과 차량제어

## 지난대회의 문제점

차량제어는 기본적으로 Path Planning과 깊은 연관을 가진다.경로 생성에서 넘겨준 값에 따라서, 
그에 맞는 제어가 필요하다. 

지난 대회에서는 A*알고리즘을 기반으로 하여 경로를 생성하였는데,
노드를 이용해 좌표를 표현한 값을 받아서 제어하였다.

하지만 GPS 데이터를 사용할 수 없는 상황에서
정밀한 제어를 하는데 한계가 있었다.
***
## 다가오는 대회를 위한 경로생성 알고리즘 및 차량제어 방법
본 대회에서는 기존의 경로생성 알고리즘으로 A*알고리즘을 사용하지 않고 새로운 알고리즘을 사용한다.

알고리즘의 골자는 차량이 가야할 경로를 양옆 차선 밑 장애물을 고려하여 2차함수로 표현한다.

2차함수를 통해서 앞으로 나아가야할 경로의 기울기 밑 cross_track_error를 리턴한다.

위의 리턴한 값을 통해서 차량 제어를 하게 되는데, 사용되는 알고리즘은 "Stanley-method" 이다.

> (참조: http://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&ved=0ahUKEwjd1Kmy8N7YAhVMErwKHf9fCmkQFgg3MAI&url=http%3A%2F%2Fisl.ecst.csuchico.edu%2FDOCS%2Fdarpa2005%2FDARPA%25202005%2520Stanley.pdf&usg=AOvVaw0M0mButLrBcdEjFGPwhQJ8)

# Stanley-method

Stanley-method는 2005년 DARPA(Defense Advanced Research Projects Agency) Grand Challenge

에서 Stanford 대학교의 자율주행차량 Stanley에 적용된 경로추종 알고리즘이다.

알고리즘의 기본 원리는 아래와 같다.

![stanley1](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/stanley1.png)
![stanley2](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/stanley2.png)



## 알고리즘 구성 요소
> δ(t) = ψ(t) + arctan ( kχ(t) / ν(t) )

* χ(t)는 차량에서 가장 가까운 경로 상의 점, 다른 말로 cross_track_error이다.

* ψ(t)는 cross_track_error이 일어난 점에서의 접선과 현재 차량의 직선 진행 방향의 yaw각 차이를 의미한다.

* ν(t)는 현재 차량의 속도를 나타낸다.

* k는 이득 매개변수(Gain Parameter)로써 실험값을 통해 가장 적절한 값을 도출해야 한다. k값이 적정하지 않을 경우, 조향각에 이상이 생기고 모터에 무리가 갈 수 있다.

## 알고리즘 변형

Stanley 알고리즘은 본래 GPS를 이용해 경로를 생성하고, 그에 따른 제어를 위한 알고리즘이지만

경로 생성에서 리턴되는 값을 통해서 GPS를 사용하지 않고 알고리즘에 적용시킬 수 있다.

cross_track_error을 측정하는 점을 찾을 때, 차량보다 일정거리 앞에서 점을 찾아 ψ(t)값과 χ(t)값을 반환한다.

ν(t)는 본래 GPS를 통해 실시간 차량의 속도를 리턴받아야 하지만 본 차량에서는 일정속도를 주어준다.

## 단점 보완

Stanley-method의 경우, 조향각이 단위시간에 따라 예민하게 산출된다. 

이는 즉각적인 반응이 가능하다는 장점이기도 하지만 단점이기도 하다. 

조향명령값의 불안정은 조향모터에 스트레스를 가중시켜 장시간 주행시 모터에 무리를 줄 수 있다.

그렇기 때문에 필터를 적용하여 조향명령값의 안정성을 높힐 필요가 있다.

기본적인 필터식

> S = (a)S1 + (1-a)S2

* S1은 이전에 계산된 조향각이고, S2는 현재 계산된 조향각이다.

* a는 조절값으로 실험을 통해 적정값을 도출해야하는 과제가 있다.

# Misson별 계획

## CROSS-WALK
1. 미션 설명
* 횡단보도 앞 정지선에서 3초간 정차 후 출발
* 정지선 앞 3m이내(기준선으로 표시)에서 정차(뒷바퀴가 기준선을 통과한 상태이여야 함)

2. 미션 포인트
* 앞바퀴가 정지선을 침범하지 않는다
* 3초 이상 정차해야 한다

3. 코드 작성
* 정지선 일정거리 앞에서 정지하도록 제어 
* realtime을 이용하여 시간 계산

## S-CURVE

## MOVING-OBSTACLE
1. 미션 설명
* 차로에 진입하는 동적장애물을 인식하여 기준선(감지선)을 통과 후 정차
* 동적장애물이 제거된 후 출발하여 주행

2. 미션 포인트
* 기준선 이전에 정지하지 않기
* 장애물과 충돌하지 않기

3. 코드 작성
* 장애물과의 거리를 계산하여 근접거리에서 정차
* 장애물이 완전히 벗어났다고 판단되는 거리(실험값 필요)가 되면 다시 정상 주행

## U-TURN

## PARKING





> 위에서 언급되지 않은 미션의 경우 default 주행 코드로 수행 가능


