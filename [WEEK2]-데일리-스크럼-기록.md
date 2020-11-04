# DAY 2

## 토론
- Label의 Color를 hex code로 지정하기로 함
    - 기존 string(white)에서 hex code(#ffffff)로
- filtering을 위해 각 issue가 Author, Label, Milestone, Assignee에 대한 정보를 소유하도록 함
- DB에 추가하거나 수정할 사안이 발생

## 데이터베이스 수정
- assignees 테이블 생성 (issue_id, user_id 외래키로 가짐)
- issue 테이블에 생성시간(변경시간) 속성 추가
- issue테이블에서 contents 속성 제거 => comment 사용 
- comment 테이블에 생성시간 속성 추가

## 내가 만든 그 Hook
- 그 Hook이 모두의 거였어야해
- common쪽으로 올리는 것이 제안되었다
- 동의하지만, 그렇게 된다면 파일 이름도 수정하고 함수도 수정하고 해야한다.


# Day3
## 토론
- 생각해보니까 Mark as를 하면 현재 Open/Close가 다 바뀌어야한다.
    - 지금은 Toggle을 하도록 되어있고, url path를 통해서 parameter를 받아서 한 번에 하나밖에 못 받는다.
    - 그렇다면 바꿔야 하지 않을까
    - 백엔드 작업을 해야할 것 같다
    - 회의 이후 바꿨습니다👍🏻
- issue 생성 시 issue 상세 페이지로 넘어가는 부분 내일 상의 후 작업

## issue 상세 페이지 작업
- issue 상세 페이지 관련 hook 설정
    - 특정 issue id 값에 해당하는 issue만 반환 받아서 사용할 수 있게 hook 설계
    - 특정 issue id 값을 가진 issue가 가진 모든 label을 불러오는 hook 설계
- issue 관련 query 수정
    - issue id에 해당하는 속성들을 불러올 때, join을 통해 username, issue의 title 등도 불러올 수 있게 수정
    - issue id에 해당하는 label들을 불러올 때, label의 name, color 속성도 함께 가져오도록 수정
- 특정 issue id 값을 가진 comment들을 모두 불러오는 작업
    - 추후 issue owner 표시를 위해 READ_COMMENT query의 select에 user_id 추가

## 백엔드 수정
- 쿼리 동작 변경
    - Mark as 등의 동작을 위해서 기존에 설정값을 toggle하도록 한 DB 미들웨어의 동작을 바꿨습니다. 
    - 이제, 한꺼번에 변경을 해야 하는 issue의 isOpen 상태는 id를 array로 받고 isOpen값을 받아 이 상태로 일괄적으로 변경해줍니다.
    - Milestone 또한 이에 맞춰서 요청에서 보낸 isOpen의 값으로 바꾸도록 행동을 바꾸었습니다. 다만, 마일스톤은 한번에 닫히지 않는 것을 고려하여 URL routing 자체는 바꾸지 않아 parameter로 한 개의 milestone id를 받습니다. 
- 이미지 업로드 관리 API 구현 - `upload.js` (Middleware, router)
- `public/uploads`에 이미지 저장

## 에러 수정
- webpack이 bundle.js의 위치를 path를 통한 parameter가 주어진 routing을 할 때 찾지 못하는 문제를 수정하였습니다.


## 새로운 이슈 작성 페이지 수정
- 글자 수 표시 setTimeout 적용
   - 2초간 입력이 없으면 글자 수 표시
   - 2초간 표시 후 사라짐
- cancel 버튼 구현
   - Cancel 버튼 클릭시 `/issue` 로 이동

- 이미지파일업로드 구현
    - 이미지파일업로드 설정 - FormDate()
    - POST API 서버에 요청시 서버에 저장 후 이미지 URL 응답을 받음
    - 받은 이미지 URL로 상태를 저장하여 변경시 TextArea에 반영
    - 반영시 MarkDown 형식으로 Convert 후 반영