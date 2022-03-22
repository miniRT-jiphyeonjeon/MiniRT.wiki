# MiniRT

---
## 코드 작성 규칙

### 폴더 구성
```
/root
├── include
├── lib
├── src
|   ├── 범주별로 폴더화
|   └── ...
└── Makefile
```

---

### .h
- 헤더파일 분류에 대해서는 논의 예정
- libft_type.h에 있는 t_bool, t_res 활용하기 

---

### 접두사 | 접미사
- 동적할당과 관련된 경우 `new_`와 `del_`로 시작
- bool 함수의 경우 `is_`로 시작
- libft에 속하는 함수는 모두 `ft_`로 시작
    - 단, 이 안에서도 동적할당, bool 함수의 경우 위의 규칙을 따름
- 함수포인터는 `_f`로 종료

### 함수명 | 변수명
- libft는 기존에 있는 함수를 모방한 것들이 대부분이라 단어 사이의 `_`가 생략되어있지만 그 외의 함수명은 단어 사이에 `_`를 사용하여 작성 `ex) logo_print()`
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

---
## 커밋메세지 작성 규칙
> conventional commit extension 사용

### type & gitmoji
- feat:✨ 새로운 코드 추가
- fix:🐛 버그 수정
- docs:📝 문서 수정
- style:🚨 norm 수정
- refactor:♻️ 코드 리팩토링
- test:🧪 테스트 코드
- build:🏗️ 빌드 시스템 (=make)
- ci:👷 github action
- chore:🩹 자잘한 수정
- revert:⏪️ 커밋 되돌리기

### title
- 제목은 영어로 작성
- 동사 원형으로 시작
- 첫 글자는 대문자로 작성
    - Add, Fix, Remove ...

### body
- 상대방이 이해할 수 있도록 충분히 자세하게 작성하기
- 이해할 수 있다는 것은 이 커밋이 왜 필요했는지, 어떤식으로 수정되었는지, 어떤 결과가 나왔는지를 담고 있음을 의미

### footer
- 연관된 github issue 번호 기입하기

