# 우리가 쓸 기술
* 프레임워크: 미정

# Multi Processing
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
오류를 피하기 위해 `if __name__ == '__main__':`를 사용하여 프로그램의 '진입점'을 보호해야 합니다.
# 개념
## 구조
## MapReduce

# 프레임워크
## Hadoop
## Spark