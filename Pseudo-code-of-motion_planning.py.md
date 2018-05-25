(작성자: 김홍빈)
# [obstacle_avoidance]
## Pseudo code
```
조사 반지름 = 500(cm);
loop while 협로, 정적장애물, 또는 S커브 미션을 수행중일 때:
	
	data = 2x37 행렬;
	# 1행에는 laser가 그 각도에서 이미 장애물에 부딫혔는지를 나타내는 boolean 값을 저장
	# 2행에는 가장 멀리 나아간 laser의 길이를 저장

	current_frame에 lidar에서 읽어 온 한 프레임 저장;
	
	if current_frame이 None이 아니면:
		for r을 0부터 조사 반지름까지 1씩 증가시키며:
			for theta를 0도부터 180도까지 5도씩 증가시키며:
				x에 r * cos(theta)를 저장;
				y에 r * sin(theta)를 저장;
				
				if 그 각도에서 아직 장애물에 부딫힌 적이 없다면:
					그 각도에서 멀리 나아간 laser의 길이를 r로 변경;

				if current_frame[y][x] 자리에 장애물이 있으면:
					그 각도에서 장애물에 부딪힌 적이 있다고 기록;
```