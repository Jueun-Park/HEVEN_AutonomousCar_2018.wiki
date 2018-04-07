# 참고할 링크
[Build/Compile OpenCV 3.4 in Windows with CUDA 9.1 and Intel MKL + TBB](https://jamesbowley.co.uk/build-compile-opencv-3-4-in-windows-with-cuda-9-0-and-intel-mkl-tbb/)

# opencv UMat
```image_umat = cv2.UMat(image)```

* ndarray 형식을 UMat 형식으로 바꾼다.

```
    gray = cv2.cvtColor(image_umat, cv2.COLOR_BGR2GRAY)  # 영상을 흑백으로
    faces = face_cascade.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=5,
        minSize=(30, 30)
    )
```
* UMat 형식의 인스턴스를 cv의 메서드에 ndarray 넣듯이 넣으면 연산이 gpu로 넘어간다.
* 위 코드에서 ```gray```의 타입도 ```UMat```이다.

# 실험 (2018.01.31)
## 100 frame 처리 속도 측정
* 결과: 그냥 비슷함. 이유는 알 수 없으나 다음과 같이 추측
* 이유 추측: 
    1. 실험 코드를 잘못 짜거나 한 등의 이유로 gpu로 연산이 안 넘어갔거나
    2. 얼굴 인식 한 개만 하는 코드라서 cpu랑 연산 속도 차이가 많이 안 났거나
### Code
```
import cv2
import time

face_cascade = cv2.CascadeClassifier('/home/heven2018/PycharmProjects/HEVEN_AutonomousCar_2018/venv1/lib/python3.6/site-packages/cv2/data/haarcascade_frontalface_default.xml')
check = 0
t1 = time.time()
cam = cv2.VideoCapture(0)
while True:
    t2 = time.time()
    check += 1
    ret, image = cam.read()
    # image_umat = cv2.UMat(image)
    gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # 영상을 흑백으로

    faces = face_cascade.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=5,
        minSize=(30, 30)
    )

    # print("Found {0} faces!".format(len(faces)))
    if check % 100 == 0:
        print(t2 - t1)
        t1 = time.time()

    for (x, y, w, h) in faces:
        cv2.rectangle(image, (x, y), (x + w, y + h), (0, 255, 0), 2)

    cv2.imshow("Faces found", image)

    if cv2.waitKey(1) & 0xFF == ord('q'):  # q 입력시 창 종료
        break

cam.release()
cv2.destroyAllWindows()
```
### Using UMat
```
3.7347090244293213
3.7102582454681396
4.087728977203369
3.3263065814971924
3.2923524379730225
3.3571228981018066
3.4066169261932373
4.105230331420898
3.4259331226348877
3.5433225631713867
5.109676122665405
3.302694082260132
3.3368072509765625
5.382244110107422
3.281346082687378
3.306232452392578
```

### Not Using UMat
```
4.125795364379883
3.7221860885620117
3.298081398010254
4.757153749465942
3.467395305633545
3.307831287384033
3.4638805389404297
3.2785086631774902
3.3642098903656006
3.3036186695098877
3.9944307804107666
3.5313003063201904
3.2912700176239014
3.2541563510894775
3.2859630584716797
3.720811605453491
3.3680331707000732
```