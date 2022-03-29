## 코드 작성 규칙

### 폴더 구성
```
/root
├── include
├── lib
├── src
|   ├── 범주별로 폴더화
|   └── ...
├── *.rt
└── Makefile
```
<br/>

### .h
- header 내 header include 최소화하기
- src내부의 폴더별로 header 만들어서 프로토타입 정의해서 사용하기
- libft_type.h에 있는 t_bool, t_res 활용하기 

<br/>

### 접두사 | 접미사
- 동적할당과 관련된 경우 `new_`와 `del_`로 시작
- bool 함수의 경우 `is_`로 시작
- libft에 속하는 함수는 모두 `ft_`로 시작
    - 단, 이 안에서도 동적할당, bool 함수의 경우 위의 규칙을 따름
- 함수포인터는 `_f`로 종료

<br/>

### 함수명 | 변수명
- libft는 기존에 있는 함수를 모방한 것들이 대부분이라 단어 사이의 `_`가 생략되어있지만 그 외의 함수명은 단어 사이에 `_`를 사용하여 작성 `ex) camera_set()`
- 동사가 뒤에 오도록 작성 `ex) struct_init(), num_count()`
    - 단, `new_`, `del_`, `is_`는 그대로 앞에 사용 
- 단어는 최대한 그대로 사용하고, 줄여서 사용할 단어는 협의해서 사용
    - sh == shell
    - num == number
    - str == string
    - arr == array
    - len == length
    - res == result
    - i, idx == index

