## Commit && Pull Request 규칙
> commit message는 conventional commit extension 사용

### 1. Issue 등록
### 2. Branch 생성
- (option) tracking branch 이용하기
- branch 이름은 `intra_id/issueN/issue_title`
### 3. Commit message
```
[type & gitmoji] Title

Body

Footer
```
#### type & gitmoji
- feat:✨ 새로운 코드 추가
- fix:🐛 버그 수정
- docs:📝 문서 수정
- style:🚨 norm 수정
- refactor:♻️ 코드 리팩토링
- test:🧪 테스트 코드
- build:🏗️ 빌드 시스템 (=make)
- ci:👷 github action
- chore:✏️ 자잘한 수정
- revert:⏪️ 커밋 되돌리기

#### title
- 제목은 영어로 작성
- 동사 원형으로 시작
- 첫 글자는 대문자로 작성
    - Add, Fix, Remove ...

#### body
- 핵심 요약

#### footer
- 연관된 github issue 번호 기입하기


### 4. Rebase
- tracking branch - git pull
- 일반 branch에서도 git rebase -i main branch 이용해서 미리 rebase 하기

### 5. PR
- 상대방이 이해할 수 있도록 충분히 자세하게 작성하기
- 이해할 수 있다는 것은 이 커밋이 왜 필요했는지, 어떤식으로 수정되었는지, 어떤 결과가 나왔는지를 담고 있음을 의미