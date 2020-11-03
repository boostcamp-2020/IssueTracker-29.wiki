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
- 