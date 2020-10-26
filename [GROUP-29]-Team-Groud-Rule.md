# 팀 그라운드 룰

## 자바스크립트 규칙
### 개발과정에서 Linter를 적용하여 문법적 일관성을 꾀한다
* FE는 [Airbnb React 가이드](https://github.com/airbnb/javascript/tree/master/react)를 준수하며, BE는 [eslint-config-airbnb-base](https://www.npmjs.com/package/eslint-config-airbnb-base)를 사용한다.
### 비동기 작업은 콜백 지옥이 만들어지지 않도록 한다
* 콜백을 한 단계 더하기보다는 Promise를 지향한다.
* Promise를 지향하기보다는 async/await 방식을 지향한다.
    * API와의 통신 등 error-proof하지 않은 부분의 async/await를 사용하는 경우, try/catch를 사용하여 에러 처리를 한다.

## Git을 통한 협업 규칙
git branch, 이슈 관리, 커밋
### git branch
* 기본 규칙은 [우아한 형제들의 Git-flow 전략](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)을 따른다.
### 이슈 관리
* 주차별로 Git Project를 생성하고, 기능별로 Git issue를 등록한다.
### 커밋 규칙
커밋 규칙은 [해당 블로그](https://velog.io/@recordboy/깃-커밋-메시지-컨벤션Git-Commit-Message-Convention)를 참고하였다.
#### 제목
* 커밋 제목은 커밋의 타입과 커밋에 대한 요약으로 구성한다. ex) [TYPE] 제목
* 타입은 이하 중 하나를 택일하여 붙인인다.
    * 기능(FEAT): 새로운 기능을 추가
    * 버그(FIX): 버그 수정
    * 리팩토링(REFACTOR): 코드 리팩토링
    * 형식(STYLE): 코드 형식, 정렬, 주석 등의 변경(동작에 영향을 주는 코드 변경 없음)
    * 테스트(TEST): 테스트 추가, 테스트 리팩토링(제품 코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
    * 문서(DOCS): 문서 수정(제품 코드 수정 없음)
    * 기타(CHORE): 빌드 업무 수정, 패키지 매니저 설정 등 위에 해당되지 않는 모든 변경(제품 코드 수정 없음)
* 제목의 길이는 내용을 설명하면서도 길이를 80자 이내로 한다. 그 이상이 되는 경우 자세한 내용은 본문으로 내린다.
* 마지막에 마침표를 붙이지 않는다.
#### 본문
* 내용은 어떻게 변경하였는지 보다 무엇을, 왜 변경하였는지 설명한다.
* 본문은 CLI의 경우 git commit -m "Title" -m "Detail"의 방식으로 커밋한다.
* 본문의 길이는 한 줄에 80자를 넘기지 않도록 한다. 그 이상이 될 경우 문장을 분리하여 새 줄로 바꾼다.
 
## 코드 리뷰 규칙
### 개발자의 입장에서 코드를 리뷰한다
* 코드의 입장에서 개발자를 리뷰하지 않도록 한다.
* 코드 포맷뿐만 아니라 건설적이고 지속 가능한 팀으로서 리뷰를 진행한다.
### 한 PR당 적어도 하나의 피드백은 남긴다
* 개발에 집중하느라 리뷰에 소홀해지지 않도록 한다.
### PR은 1일 1회 자정 12시까지 보낸다.
* PR에 대한 coment는 데일리 스크럼 전인 10시까지 작성한다.
* PR 제목은 캠퍼 아이디와 PR에 대한 요약으로 구성한다. ex) [J000] 제목
* PR 내용은 작업한 기능을 리스트 형식으로 작성한다.