
통신 프로그램
* 제어에서 받은 정보로 통신 패킷 만들어서 플랫폼으로 보내기
* 플랫폼에서 통신 패킷 받아와서 제어로 보내기
* 패킷 세부 형식(byte array)은 책자 참조

**RS-232/USB 케이블 연결 시 플랫폼 시리얼 포트의 아래쪽 포트 이용(위는 관리자용)**


# 중요 사항
* 적어도 1초에 한 번씩 write 데이터가 들어가야 한다.
* 플랫폼이 fps100 정도로 신호를 보내는데, serial.Serial.readline() 메서드가 실행될 때만 Upper로 가지고 올 수 있다. 따라서 읽기 메서드의 fps가 플랫폼의 데이터를 가져오는 fps가 된다.
* 플랫폼이 보내는 신호 중에 ALIVE byte 가 있는데, 플랫폼이 100fps로 보내는 신호 동안 1씩 증가시키면서 보낸다. 따라서 받은 ALIVE byte 를 그대로 쓰기 byte 에 넣어서 serial.Serial.write() 메서드에 넣어주면 플랫폼이 알아서 현재 플랫폼의 ALIVE byte와 비교해서 그 차가 100이 안 넘을 때 AUTO mode가 연속적으로 작동한다. 그렇지 않으면 AUTO_FAIL.

**쓰기 메서드와 읽기 메서드가 병렬적으로 실행되어야 함**


***

**!!!(아래 설명에 해당하는 코드는 다른 코드가 새로 작성되어서 사용하지 않습니다)**
# Module
```
import serial  # 시리얼 통신용
import time  # 엔코더 측정, 딜레이 측정
import math  # pi 사용
import threading  # for a test, main 코드에서는 멀티 프로세싱 사용하는 게 목표
```
* (참고) [PySerial Documentation](http://pyserial.readthedocs.io/en/latest/shortintro.html)

# API
## ```class communication.PlatformSerial```
### ```__init__(platform_port)```
#### Parameters
* ```platform_port``` port 이름
#### Instance Variable
* ```self.platform``` port 이름

* ```self.ser```
    - serial.Serial 의 인스턴스, 통신 baud rate 는 115200

* ```self.reading_data```
    - 플랫폼에서 읽은 한 줄 정보를 담는다. 14자리 byte array

* ```self.writing_data```
    - 플랫폼에 쓸 한 줄 정보를 담는다. 초기값은 다음과 같다.
    ```
    >>> writing_data = bytearray.fromhex("5354580000000000000001000D0A")
    >>> writing_data
    bytearray(b'STX\x00\x00\x00\x00\x00\x00\x00\x01\x00\r\n')
    ```

* ```self.speed_for_write```, ```self.steer_for_write```, ```self.brake_for_write```
    - 쓰기용 데이터

* ```self.check```, ```self.present_time```, ```self.past_time```
    - ```communication.test_write_to_platform()``` 에서 steer값을 변경하는 시간을 재는 데 사용함

### ```_read()```
#### Algorithm
1. ```serial.Serial.readline()```을 이용해 한 줄 받아옴
2. Data Parsing
    1. STEER 값: 읽기 편하도록 integer로 변환
    2. ENC 값: 시간과 DISTANCE_PER_PULSE 값을 이용해서 계산

### ```_write()```
#### Algorithm
1. speed 는 0에서 200 사이의 값 (두 개 byte 사용, 첫 byte는 0)
2. steer 값 쓰기 형식에 맞추어 변환 (두 개 byte 사용, -2000에서 2000 사이의 값)
3. 필요 시 brake 값 입력 가능 (defualt=0, 1에서 33 사이의 값 가능)

### ```get_data_real_time()```
* ```communication._read()``` 를 이용해 플랫폼 데이터를 실시간으로 읽음
* 읽기만 통신 테스트 할 경우 사용
#### Algorithm
1. loop
    1. ```_read()``` 실행

### ```test_write_to_platform()```
* 읽기와 쓰기 동시에 threading 테스트 하기 위한 steer 값 변경 메서드
#### Algorithm
1. check % 3 이
    1. 0일 때
        * 왼쪽으로 조향
    2. 1일 때
        * 직진으로 조향
    3. 2일 때
        * 오른쪽으로 조향
2. 1초가 지날 때마다 check 값 1 증가

### ```test_communication_main()```
* 읽기와 쓰기 동시에 테스트, threading 사용
* thread 생성-실행을 loop로 묶어서 전체 프로그램을 실행시킨다.
#### Algorithm
1. thread 생성
2. thread 실행
#### 사용법
1. Upper의 USB와 플랫폼의 RS232를 연결한다.
2. 리모컨을 켠 뒤, 플랫폼을 켜서 Manual 모드로 진입한다.
3. 아래 코드를 실행시키고 리모컨의 스위치를 작동하여 Auto 모드로 진입한다.
```
if __name__ == '__main__':
    port = 'COM4'
    # e.g. /dev/ttyUSB0 on GNU/Linux or COM3 on Windows.
    platform = PlatformSerial(port)
    print('CONNECTED')

    while True:
        platform.test_communication_main()
```
4. 플랫폼이 Auto 모드에 잘 진입하면 성공. Auto_Fail이 될 경우 1분 이상 Auto_Fail을 유지하지 않도록 한다. 브레이크 과열 위험.