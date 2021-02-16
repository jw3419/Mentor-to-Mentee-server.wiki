
# Git

### branch 이름 형식
- 항상 자신의 branch 위치 확인하고 작업하기
> feature/#issueNumber/description

### Commit message 형식
- title : `[client/server] update-mainpage`
- desc : path, function을 포함해서 구체적이게 서술할 것

[좋은 커밋메세지 작성하는 방법](https://blog.ull.im/engineering/2019/03/10/logs-on-git.html)

### node & npm 버전 통일
- node version: v12.18.3
- npm version: 6.14.6

--- 

# Code Style

### 변수 이름 ⎮ Camel-case
- clientLogin

### 파일 & 생성자 이름 ⎮ Pascal-case
- ClientSide

## js

### 라이브러리

- 합의한 라이브러리 외의 라이브러리를 설치할 경우 미리 공유한다.

### 함수

- 작명 규칙: 길어지더라도 동사형, 함수가 하는 일을 서술적으로 작성한다. camelCase
- 이벤트 리스너의 이름은 `handle`로 시작한다.
- 같은 문맥 안에서 맥락이 같은 기능은 동일한 동사를 사용한다. (ex: add와 insert, delete와 remove 통일) 반대로 유사하지만 다른 맥락의 기능이 있다면 이름으로 역할이 구분되어야 한다.
- 단일 책임 원칙. 함수는 한 가지 일만 해야한다.
- DRY. 반복되는 코드는 분리한다.
- 지역변수는 스코프 최상단에 선언한다.

### 변수

- 작명 규칙: 명사. camelCase
- 조건자와 boolean타입은 is로 시작한다.
- 의미 구분이 불분명한 이름은 사용하지 않는다. (ex: info와 data)
- 착시를 일으키는 유사한 이름은 지양한다. (user와 users 대신 userGroup등을 사용)

### 주석

- 가능한 코드만으로 의미가 전달되어야한다. 위의 규칙을 모두 지키려고 노력했음에도 부득이한 경우 주석을 작성한다.
- 기능의 중요성을 강조하는 경우
- 경고용 주석

# DB
- 컬렉션 복수형
- Snake-case
