과정
===========

Canny Edge Detection 결과 
-------------------------
![Line Detection](https://blogfiles.pstatic.net/MjAxODAxMDVfODkg/MDAxNTE1MTMwMzYzODA3.EkNPGvpqE0629p9cxzBfCR4rGGLNMDiuWTWctTyow6gg.EJPO5u3qTe2SzH8VnK19hRWhSQejMTrbBv33ioERg0Ag.PNG.jglee7201/image.png)

2개의 캠을 동시에 켜서 동시에 저장 가능
------------------------------------
![2Cams](https://blogfiles.pstatic.net/MjAxODAxMDZfMTUg/MDAxNTE1MjMxNjI4MDg5.YyIdnj1M5E4F7jtPN05qDPmSYEqJZDAGdTUga8hBWV0g.zRfnR0Jdlixo1RrSx__cAEagT1BD3eVS3tJpjPYWH2Ig.PNG.jglee7201/image.png)




    def WriteVideo():
        try:
            print('카메라를 구동합니다.')
            cap1 = cv2.VideoCapture(0)
            cap2 = cv2.VideoCapture(2)
        except:
            print('카메라 구동 실패')
            return
    
        fps1 = 30.0
        width1 = int(cap1.get(3))
        height1 = int(cap1.get(4))
        fcc1 = cv2.VideoWriter_fourcc('D', 'I', 'V', 'X')

        out1 = cv2.VideoWriter('Cam1.avi', fcc1, fps1, (width1, height1))
        print('1 Cam 녹화를 시작합니다.')

        fps2 = 30.0
        width2 = int(cap2.get(3))
        height2 = int(cap2.get(4))
        fcc2 = cv2.VideoWriter_fourcc('D', 'I', 'V', 'X')

        out2 = cv2.VideoWriter('Cam2.avi', fcc2, fps2, (width2, height2))
        print('2 Cam 녹화를 시작합니다.')

        while True:
            ret, frame1 = cap1.read()
            ret, frame2 = cap2.read()
    
            if not ret:
                print('비디오 읽기 오류')
                break

            cv2.imshow('Video1', frame1)
            cv2.imshow('Video2', frame2)
    
            out1.write(frame1)
            out2.write(frame2)

            k = cv2.waitKey(1) & 0xFF
            if k == 27:
                print('녹화를 종료합니다.')
                break

        cap1.release()
        cap2.release()
        out1.release()
        out2.release()
        cv2.destroyAllWindows()


    WriteVideo()


*******************************
Cam 실시간 영상으로 Edge 따기
![](https://blogfiles.pstatic.net/MjAxODAxMDZfMjk3/MDAxNTE1MjQyMzcyMTI2.8Nf2fm-jPAIgBpK6lFmpwQKnIXSgnQCQyfNlB3k7xzMg.vSCAOxMQXyaXwbPeBqXJYIW-DaBa5lPNAE1ScN6CDnQg.PNG.jglee7201/image.png)

![](https://blogfiles.pstatic.net/MjAxODAxMDZfNDMg/MDAxNTE1MjQyNjY3NTkz.ZZtZsqLnF7WXgE3Nddmuo9gyN6Vrj59Yj4MxbJJYjh8g.2nTDl4PrBeFsdVpm2Pny7e5eOj2RjLi2StQwm7htZ9Ug.PNG.jglee7201/image.png)

import numpy as np
import cv2

def VideoEdge():
    try:
        print('카메라를 구동합니다.')
        cap = cv2.VideoCapture(0)
    except:
        print('카메라 구동 실패')
        return

    cap.set(3, 1280)
    cap.set(4, 720)

    while True:
        ret, frame = cap.read()

        if not ret:
            print('비디오 읽기 오류')
            break

        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        cv2.imshow('VIDEO', gray)
        
        edge = cv2.Canny(frame, 150, 250)
        cv2.imshow('Canny Edge', edge)

        k = cv2.waitKey(1) & 0xFF
        if k == 27:
            break

    cap.release()
    cv2.destroyAllWindows()






VideoEdge()




부록
=======================




OpenCV 입문용 블로그
--------------------------------


<http://sams.epaiai.com/221003286930>

***

표지판 관련 2017년도 대회 규정
-------------------------------

![Sign](https://postfiles.pstatic.net/MjAxODAxMDRfMTE1/MDAxNTE1MDczNTQ4ODY4.9fnwx199CL7Xm6obZHsBesXGzwcZGp13Bq9DLt9QsA4g.fSzcWuqLzvatZdmL5YzHZG0qy2iZQMHHcZC5PoCWG-Ig.PNG.jglee7201/1.png?type=w773)

![Sign2](https://postfiles.pstatic.net/MjAxODAxMDRfMzkg/MDAxNTE1MDczNTU0Mjgx.2fwJL9Zv-BT0zmHezhNQlZXxoadIntqj0qjMTv6ttj8g.15V4d3cSBumu-sFiWhhfPmM0IeEpIGVQnVTzCP0FAuwg.PNG.jglee7201/2.png?type=w773)