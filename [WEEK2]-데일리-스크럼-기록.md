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
   
   
   
# Day4

## 토론
### DB 설계 변경
- 또 DB 설계를 바꿔야할 것 같다는 비통한 소식😰
    - 글 보기와 글 쓰기에서 나오는 예쁜 프로필 사진을 위하여 user DB에 profile 사진의 경로를 추가하자는 이야기
    - 또, GitHub를 관찰한 결과 글 상세보기와 목록보기에서 닫힌 시간 표기가 달랐다
        - 상세보기에서는 처음 썼을 때 시간
        - 목록보기에서는 Open/Close를 했을 때 초기화되는 시간
        - changed_at을 만든지 하루도 안 되어 created_at도 만들어야 한다는 뜻...

## 배포 도중 발생한 정체불명의 문제⛔️
- 80번 port를 webpack이 차지하는 문제가 발생
- kill을 이용해 죽이고 죽여도 다른 PID를 갖고 다시 살아나는 근성가이의 모습을 보였다?
- 아직도 원인을 모름
- 놀라운 동서고금의 진리 리부팅을 통해 해결했습니다
    - 차가 망가지면 내렸다가 다시 타는 개발자 클라쓰

## issue 상세페이지 작업
- header 부분
    - comment 수, 생성 후 지난 시간, 생성한 유저 등 출력
    - Edit 버튼 클릭 시 issue 이름 변경 가능하게 구현
- body의 comment 출력 부분
    - 해당 issue에 포함되는 모든 comment 화면에 출력
    - issue 생성 유저랑 comment 생성 유저의 id가 같을 경우 `Owner` 표시
    - comment의 contents가 markdown 형식으로 출력될 수 있도록 관련 설정 및 이미지 업로드 기능 구현
- body의 comment 생성 부분
    - issue 생성 페이지의 textarea 및 글자수 세는 기능을 가져와서 사용
    - Close issue 버튼 클릭 시 issue Close, Reopen issue 버튼 클릭 시 issue Open

## issue 추가 부분 작업
- submit 버튼
    - POST API 구현
    - SUBMIT 클릭시 해당 이슈의 상세페이지로 리다이렉트
- image 추가 버튼
    - 이미지 파일 `public/uploads` 폴더에 저장
    - 이미지 URL `http://localhost:3000/uploads`
    - 이미지 URL 마크다운 형식으로 변경

## issue 필터링 작업
- issue의 Open/Close 여부를 통한 필터링
- Author(작성자)를 통한 필터링
- label을 통한 필터링
- Milestone을 통한 필터링

## 여러 페이지에서 공통으로 사용되는 컴포넌트 common 디렉토리로 이동
- context를 넣었습니다
    - Context가 바뀌면 useContext(Context)를 시행한 component가 몽땅 re-render됩니다.
    - 그래서 {state, setState} 형태로만 넣었서 하나씩 3개의 Provider를 제공했습니다. 
    - 그랬더니 조금 모양이 더러워진 거 같아서... 조금...그런데... 옮기는 것을 고민하고 있씁니다. 그런데 옮겨봤자 결국 그냥 옮긴 거 뿐이라는 게 걸리네요
- issue sidebar(assignees, labels, milestone)
- svgSettingsIcon⚙️