## mandatory 기준 Parse 설명

<img width="600" alt="001" src="https://user-images.githubusercontent.com/63245869/160775726-f6a211a8-a49e-4c14-9b33-82b9e904f7b8.png">
<br>[구조체]

## 파싱 흐름
### 1. 인자값 및 open 체크<br>
* 인자값 - 확장자명 .rt 체크
```shell
./minirt cjang.rt		(o)

./minirt test1.rt test2.rt	(x)
./minirt			(x)
./minirt cjang			(x)
```
* open - fd 체크
```shell
./minirt cjang.rt		(o)

./minirt cjam.rt		(x)
```
### 2. gnl과 split을 이용하여 문자열로 파싱<br>
* gnl - open한 결과값인 fd값을 이용하여 get_next_line으로 한 줄씩 읽음
* split - 개행문자를 제외한 white space를 기준으로 split

### 3. 문자열에서 도형의 타입, 들어와야 할 정보 개수 체크<br>
* 도형 타입 - split한 문자열의 맨 앞의 값이 해당하는 도형의 문자열인지 아닌지 체크
* 정보 개수 - 도형 타입과 들어와야 할 정보 개수가 유효한지 체크
```shell
A 0.2				255,255,255	(o)
C -2,2,1	-1,1,1	90			(o)
L 0,20,0		0.6	255,255,255	(o)
sp 0,-100.5,-1		200	204,204,0	(o)
cy 1,-0.5,-1	0,1,0   1 1	204,153,51	(o)
pl 0,0,-5	0,0,1		30,127,30	(o)

# 도형 타입
0.2				255,255,255	(x)
PL 0,0,-5	0,0,1		30,127,30	(x)
B -2,2,1	-1,1,1	90			(x)

# 정보 개수
pl 0,0,-5	0,0,1	1 1	30,127,30	(x)
pl 1,2,3					(x)
pl 1, 2, 3	0, 0, 1		30,127,30	(x)
pl 1 , 2 , 3	0,0,1		30,127,30	(x)
```

### 4. vector값 쉼표 기준 파싱, char * 형에서 double형으로 변경.<br>
* vector(x,y,z)값 - 쉼표를 기준으로 파싱
```shell
pl 0a,0,-5	0,0,1		30,127,30	(x)
pl 0,0,-5	0,0		bb,127,30	(x)
```
### 5. double형으로 변경하면서 값 범위 체크<br>
* 값 범위 - 과제에 나와있는 기준값 이내인지 체크
```shell
#  [x,y,z point]		[normalized vector]	[ratio]	[d]	[h]	[FOV]	[RGB]
A							[0-1]				[0-255],[0-255],[0-255]	(o)
C  [none],[none],[none]		[-1~1],[-1~1],[-1~1]				[0-180]				(o)
L  [none],[none],[none]					[0-1]				[0-255],[0-255],[0-255]	(o)
sp [none],[none],[none]						[none]			[0-255],[0-255],[0-255]	(o)
cy [none],[none],[none]		[-1~1],[-1~1],[-1~1]		[none]	[none]		[0-255],[0-255],[0-255]	(o)
pl [none],[none],[none]		[-1~1],[-1~1],[-1~1]					[0-255],[0-255],[0-255]	(o)
# 이외는 x
```
### 6. double 값들을 해당 타입의 구조체에 정의<br>
* 값 - 필요한 값에 맞게 정의
```shell
#  [x,y,z point]		[normalized vector]	[ratio]	[d]	[h]	[FOV]	[RGB]
[n_v]	[-1~1],[-1~1],[-1~1] 범위 내라면, 길이를 1로 재설정
[d]	d * 2
[RGB]	[0-255],[0-255],[0-255] -> [0-1],[0-1],[0-1]
```