# 우리가 쓸 기술
* 프레임워크: `CUDA-9.1`

# 목적
GPU를 활용하여 기존보다 빠른 연산을 하고자 한다. 다량의 연산이 필요한 곳에 GPU 연산을 하여 보다 빠른 결과물을 도출하고, 여러 프로그램들을 병렬로 구동하여 경제적으로 자원을 활용하고 각각의 프로그램들의 응답성을 높인다.

# PyCuda
## Multi Processing과 연산 속도 비교
### 400개의 난수들을 2배 증가시키는 단순 연산
#### CUDA
```
import pycuda.autoinit
import pycuda.driver as cuda
import numpy
import easycuda as ezcuda
import time

from pycuda.compiler import SourceModule

doublify = """
  __global__ void doublify(float *a)
  {
    int idx = threadIdx.x + threadIdx.y*4;
    a[idx] *= 2;
  }
"""
a = numpy.random.randn(400).astype(numpy.float32)
a_gpu = cuda.mem_alloc(a.nbytes)
cuda.memcpy_htod(a_gpu, a)
fin_doublify = numpy.empty_like(a)
func1 = ezcuda.getFunction("doublify", doublify)
start = time.time()
func1(a_gpu, block=(40, 20, 1))
end = time.time()
cuda.memcpy_dtoh(fin_doublify, a_gpu)
print(fin_doublify)
print(end-start)
```
#### Multi Processing
```
from multiprocessing import Pool
import numpy
import time

def doublify(a): 
    a *= 2
    return a

if __name__=='__main__':
    a = numpy.random.randn(400).astype(numpy.float32)
    start = time.time()
    with Pool(10) as p:
        print(p.map(doublify, a))
    end = time.time()
    print(end-start)
```
오류를 피하기 위해 `if __name__ == '__main__':`를 사용하여 프로그램의 '진입점'을 보호해야 합니다.
CUDA 연산의 경우 `0.0010979175567626953`의 시간이 걸린 반면, Multi Processing 연산의 경우 `0.32848310470581055`의 시간이 걸렸다. CUDA 연산을 했을 때, Multi Processing 연산보다 대략 200배 이상의 속도 증가를 경험했다.

# 계획
* CUDA는 GPU 프로세스 블럭의 사이즈를 정해줄 수 있다. 따라서 각각의 연산이나 프로그램에 할당해 줄 최적의 블럭 사이즈를 결정하는 것이 필요하다.
* CUDA와 Multi Processing을 적절히 섞을 방안을 고려해야 한다.


# Multi Processing
아래는 Multi Processing의 기본이다. Multi Processing의 방법은 Pool, Process, Queue가 있다. 연산 방법에 따라 적절한 기술을 접목해야 한다.
*pool, process중 뭘써야 할지 결정
*가능하다면 각 함수별로도 멀티프로세싱(pool)을 이용하여 연산

## Pool
```
from multiprocessing import Pool 
def f(x): return x*x 
if __name__=='__main__': 
	with Pool(5) as p: 
		print(p.map(f, [1, 2, 3]))
# Output: [1, 4, 9]
```
## Process 클래스
### Process 객체 생성후 start() 메소드 호출
```
from multiprocessing import Process 
def f(name): 
	print ('hello', name) 
if __name__=='__main__':
	p=Process(target=f, args=('bob',))
	p.start() 
	p.join()
```
### Process ID 표시
```
from multiprocessing import Process 
import os 
def info(title): 
	print(title) 
	print('module name:', __name__) 
	print('parent process:', os.getppid()) 
	print('process id:', os.getpid()) 
def f(name): 
	info('function f') 
	print('hello', name) 
if __name__ == '__main__':
	info('main line') 
	p = Process(target=f, args=('bob',))
	p.start() 
	p.join()
```
## 프로세스간 데이터공유방법(메모리공유)
### 1.큐(Queue)
```
from multi processing import Process , Queue 
def f ( q ) : 
    q . put ( 42 , None , 'hello' ]) 
    if __name__ == '__main__' : 
        q = Queue () 
        p = Process ( target = f , args = ( q ,)) 
        p . start () 
        print ( q . get ()) # prints "[42 None, ' hello '] " 
        p . join ()
```
### 2. 파이프(pipe)
```
from multi processing import Process , Pipe 
def f ( conn ) : 
    conn . send ( 42 , None , 'hello' ) 
    conn . close ()
if __name__ == '__main__' : 
    parent_conn , child_conn = Pipe () 
    p = Process ( target = f , args = ( child_conn ,)) 
    p . start () 
    print ( parent_conn . recv ()) # prints "[42 None 'hello'] " 
    p . join ()
```
## 프로세스간 동기화
```
from multi processing import Process , Lock 
def f ( l , i ) : 
    l . acquire () 
    try : 
        print ( 'hello world' , i ) 
    finally : 
        l . release () 
if __name__ == '__main__' : 
    lock = Lock () 
    for num in range ( 10 ) : 
        Process ( target = f , args = ( lock , num )) . start ()
```
## 프로세스간 상태공유(데이터)

### 1. 공유메모리
```
from multi processing import Process , Value , Array 
def f ( n , a ) : 
    n . value = 3.1415927
    for i in range ( len ( a )) : 
        a [ i ] = - a [ i ] 
if __name__ == '__main__' : 
    num = Value ( 'd' , 0.0 ) 
    arr = Array ( 'i' , range ( 10 )) 
    p = Process ( target = f , args = ( num , arr )) 
    p . start () 
    p . join () 
    print ( num . value ) 
    print ( arr [:])
```
출력값
```
3.1415927
[0, -1, -2, -3, -4, -5, -6, -7, -8, -9]
```
### 2.서버프로세스
```
from multi processing import Process , Manager 
def f ( d , l ) : 
    d [ 1 ] = '1' 
    d [ '2' ] = 2 
    d [ 0.25 ] = None 
    l . reverse () 
if __name__ == '__main__' : 
    with Manager () as manager : 
        d = manager . dict () 
        l = manager . list ( range ( 10 )) 
        p = Process ( target = f , args = ( d , l )) 
        p . start () 
        p . join () 
        print ( d ) 
        print ( l )
```
출력값
```
{ 0.25 : None , 1 : '1' , '2' : 2 } 
[ 9 , 8 , 7 , 6 , 5 , 4 , 3 , 2 , 1 , 0 ]
```
## 그 외
```
run() : 프로세스가 수행할 작업을 나타내기
start() : 프로세스의 처리시작
(2회이상 호출불가, 각 프로세스의 run()불러오기)

Join() : 프로세스가 완료될때까지 block 해주는 역할, 괄호에는 timeout 이 들어가 몇 초 이상 차단
Is_alive() : 프로세스가 실행중인지 확인
Daemon : 데몬프로세스
Pid : 프로세스 id값 반환
Exitcode : 자식프로세스의 종료코드
(완료시 음수반환, 진행중일경우 None)
Authkey : 프로세스 인증키




오류를 피하기 위해 `if __name__ == '__main__':`를 사용하여 프로그램의 '진입점'을 보호해야 합니다.
```