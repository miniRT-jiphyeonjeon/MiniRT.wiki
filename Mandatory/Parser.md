## mandatory 기준 Parse 설명

<img width="600" alt="001" src="https://user-images.githubusercontent.com/63245869/160775726-f6a211a8-a49e-4c14-9b33-82b9e904f7b8.png">
<br>[구조체]

## 파싱 흐름
### 1. 인자값 및 open 체크<br>
* 인자값 - 인자개수, 확장자명 .rt 체크
* open - fd 체크

### 2. gnl과 split을 이용하여 문자열로 파싱<br>
* gnl - open한 결과값인 fd값을 이용하여 get_next_line으로 한 줄씩 읽음
* split - 개행문자를 제외한 white space를 기준으로 split

### 3. 문자열에서 도형의 타입, 들어와야 할 정보 개수 체크<br>
* 도형 타입 - split한 문자열의 맨 앞의 값이 주어진 도형의 타입인지 아닌지 체크
* 정보 개수 - 도형 타입별 들어와야 할 정보 개수가 유효한지 체크

### 4. vector값 쉼표 기준 파싱, char * 형에서 double형으로 타입변경.<br>
* vector(x,y,z)값 - 쉼표를 기준으로 파싱 후 타입 변경

### 5. double형으로 변경하면서 값 범위 체크<br>
* 값 범위 - 과제에 나와있는 기준값 이내인지 체크

### 6. double 값들을 해당 타입의 구조체에 정의<br>
* 값 - 필요한 값에 맞게 정의
