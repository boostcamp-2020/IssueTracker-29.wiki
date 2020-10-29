# Day2

### Week1 issue 생성
#### 계획 내용
* DB 테이블 생성 및 연동
* API 구현
* 로그인 기능 구현
### DB 연동 작업
* nCloud로 MySQL 서버 구축
* mysql2 모듈을 활용하여 DB 연동
### DB 테이블 생성
* 설계한 ERD대로 DB에 테이블 생성
* comment table의 title 칼럼 삭제
### comment API 구현
* 기능 요구사항에 명시된대로 comment API 구현
    * 특정 issue ID의 comment 표시
    * comment 수정
    * comment 삭제

# Day3

### milestone API 구현
* Milestone API 관련 router, middleware, database query 구현
    * API 명세 작성한 대로 router 설정(GET, POST, PUT, DELETE)
    * 각 API별 middleware 함수 구현
    * 각 API별 필요한 데이터베이스 쿼리 작성
* IssueByMilestone API 관련 구현 ( 구현 방식은 위와 동일 )
    * 해당 milestone 클릭시 관련된 issue 목록 가져오기 ( open된 issue, close된 issue 개수 포함 )
    * 해당 milestone에 새로운 issue 추가하기

* toggleMilestoneState API 구현
    * isOpen 상태 변화 API 구현
    * true -> false, false -> true
    
### label API 구현
* label API 관련 router, middleware, database query 구현
    * label API 명세를 따라 router 설정
    * 각 API 별 middleware 구현
    * 각 API 별 DB query 작성

### issue API 구현
* 모든 이슈 읽어오기
* 이슈 생성
* 이슈를 issue_id를 기반으로 가져오기
* issue를 업데이트하기
* id를 기반으로 issue 삭제하기

### user API 구현
* 회원가입/로그인 API에 대한 테스트 응답 구현
* passport, OAuth 학습
* 로그아웃 API의 사용 여부에 대해 논의중

# Day4
### FrontEnd - React 개발 환경 구축
    * Babel, Webpack 관련 패키지 설치 및 config 설정
    * React 관련 라이브러리 설치
    * 기본적인 Routing을 위한 BrowserRouter 설정 및 Routing을 보여주기 위한 /issue, / route 추가

### BackEnd - github 로그인, JWT token 생성 기능 구현
    * passport-github2를 이용한 github 로그인 기능 구현
        * USER 관련 DB Query, Router, Middleware 구현
        * GitHubStrategy 사용하여 user
        * 로그아웃을 client에서 처리하도록 구현하기로 함
    * jsonwebtoken
        * JWT token 생성 구현
        * JWT token 검증 구현