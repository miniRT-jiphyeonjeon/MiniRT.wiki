mandatory 기준 Parse 설명



![iOS 이미지](https://user-images.githubusercontent.com/63245869/160775726-f6a211a8-a49e-4c14-9b33-82b9e904f7b8.png)

### 파싱 흐름
1. 인자값 및 open 체크
minirt 파일 실행시 인자값이 유효한지 체크
인자값을 실행시켰을 때 open 유효한지 체크

2. gnl과 split을 이용하여 문자열로 파싱
open한 결과값의 fd값을 이용하여 get_next_line으로 한 줄씩 읽음
한줄마다 개행문자를 제외한 white space를 기준으로 split

3. 문자열에서 도형의 타입, 들어와야 할 정보 개수 체크
split한 문자열의 맨 앞의 값이 해당하는 도형의 문자열인지 아닌지 체크,
도형 타입과 타입에 들어와야 할 인자 개수가 유효한지 체크

4. vector값 쉼표 기준 파싱, char * 형에서 double형으로 변경. 
(x,y,z)값은 쉼표를 기준으로 파싱

5. double형으로 변경하면서 값 범위 체크

6. 변환된 값들을 해당 타입의 구조체에 정의
