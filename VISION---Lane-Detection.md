OpenCV 공부하며 가장 도움을 많이 받은 곳
--------------------------------


<http://sams.epaiai.com/221003286930>

***

각 함수에 대한 설명.
=================================
## __Sub Functions__

* Gaussian Blur
  * Input: Rotated img
  * Output: Blurred img
    * --> 가우시안 블러 처리를 해주는 함수(Opening, Closing 등의 Morpholological Transform 들을 쓰는 것 보다 훨씬 효과적일듯)

* BGR2HSV 
  * Input: Blurred img 
  * Output: HSV img
    * -->BGR 영상(이미지)를 HSV 영상(이미지)로 변환 후 HSV 가 [0, 0, 160] ~ [255, 255, 255] 사이만 추출. (명도 160 ~ 255)

* Rotate
  * Input: Raw img
  * Output: Rotated img
    * -->행렬 변환을 통해 Rotate 시켜줌.

* Lane_ROI
  * Input: 
  * Output:
    * -->차선의 Region of Interest 를 설정. PathPlanning 의 요구에 따라 길어질 수도 있음. 처음에는 일정한 부분을 보다가 첫 Frame 을 넘어가면 이전 차선 정보를 이용해 ROI 설정.

* Lane_Extract 
  * Input: dst, Canny_img, L_ROI, R_ROI
  * Output: dst --> ROI 부분 추가되고 ROI 내의 모든 Edge 부분을 탐색한 이미지.
    * -->ROI 부분을 표시해주고, Lane_ROI 내에서 Edge 로 인식되는 곳을 모두 표시

* poly_RANSAC 
  * Input: edge_ly, edge_ry, edge_lx, edge_ly, y_min, y_max
  * Output: RANSAC 한 Line
    * -->RANSAC을 통해 대표 Lane 을 추출.




 








To Do
==========================================
#### __Polynomial RANSAC 구현하기__

#### __Class 로 만들기__
나 Python 문법 몰라서 잘 못해...


