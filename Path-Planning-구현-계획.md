# 작년 Path Planning과의 차이점
작년 대회에서 쓰였던 Path Planning 코드의 작동 원리를 간단하게 요약하자면 다음과 같다.
1. 전방에 보이는 차선과 장애물들을 아래의 그림과 같이 80칸 x 80칸의 격자에 나타낸다. 각 칸에는 차선이나 장애물이 있을 경우 1, 그렇지 않을 경우 0이 기입된다. 이것을 Local map이라고 한다.

   ![](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/map.JPG)

2. Local map에서 적절한 목표지점을 선택한다.
3. A* 알고리즘을 사용해서 출발점(Local map의 밑변의 중앙)부터 2에서 선택한 목표지점까지의 경로를 list로 만들고, 이것을 제어 프로그램에게 넘겨준다. 이 list는 일련의 진행 방향을 담고 있는데, 예를 들면 다음과 같다.

   `[ ↑, ↑, ↗, →, ↗, ↑, ↑, ↗, ... ]`

한편, 이번에 새로 구현할 Path Planning은 작년의 것과 크게 두 가지 차이점이 있다.
* 격자 대신 실수 좌표계를 사용한다. 이렇게 하면 연산량이 줄어들어서 처리 시간이 단축될 것으로 예상된다.
* 경로를 미리 예측하지 않고, 처한 상황에 즉각적으로 반응한다. 이렇게 하는 데에는 두 가지의 이유가 있다.

  * Vision과 Lidar는 전방을 내다볼 수 없을 때가 있다. 이를테면 
![](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/curve.png){: width="100" height="100"}
![](https://github.com/Jueun-Park/HEVEN_AutonomousCar_2018/blob/master/img_for_md/lidar_blind.png){: width="50%" height="50%"}

