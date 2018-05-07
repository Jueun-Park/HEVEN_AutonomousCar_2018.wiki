Welcome to the HEVEN_AutonomousCar_2018 wiki!
## 자율주행 프로그램 구조
|Category|Role|Program Name|
|:--------|:--------|:--------|
|**Perception**|LiDAR Mapper|```lidar.py```|
|"|Cam Video Stream Control|```video_stream.py```|
|"|Lane Detector|```lane_cam.py```|
|"|Sign Detector|```shape_detection.py```<br>```sign_cam.py```|
|**Planning**|Motion & Prticular Condition Planner|```parabola.py```<br>```motion_planner.py```|
|**Control**|Car Speed/Steering Control|```car_control.py```|
|**Communication**|Communication with Platform|```serial_packet.py```<br>```communication.py```|
|**Process**|Main Process Management|```main.py```|
