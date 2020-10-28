# 팀 그라운드 룰

## 변경사항
* 2020-10-28
   * MERGE 커밋 머릿말 추가

## 자바스크립트 규칙
### 개발과정에서 Linter를 적용하여 문법적 일관성을 꾀한다
* FE는 [Airbnb React 가이드](https://github.com/airbnb/javascript/tree/master/react)를 준수하며, BE는 [eslint-config-airbnb-base](https://www.npmjs.com/package/eslint-config-airbnb-base)를 사용한다.
### 비동기 작업은 콜백 지옥이 만들어지지 않도록 한다
* 콜백을 한 단계 더하기보다는 Promise를 지향한다.
* Promise를 지향하기보다는 async/await 방식을 지향한다.
    * API와의 통신 등 error-proof하지 않은 부분의 async/await를 사용하는 경우, try/catch를 사용하여 에러 처리를 한다.
### 반복문/조건문의 사용은 다음과 같이 한다.
* 조건문
```
[one-line]
if (condition) return;

[multi-line]
if () {
    ...
    ...
    return;
} else if () {
    return;
} else {
    return;
}

```
* 반복문
    * forEach와 고차함수(map, filter, reduce)를 선호하되, 상황에 따라 다른 형식도 사용한다.

## 명명 규칙
명명 규칙은 [해당 블로그](https://seokzin.github.io/javascript/JavaScript-JavaScript-명명-규칙/#)를 참고하였다.
### 변수
* 자바스크립트 변수는 camelCase를 사용한다.
### 함수
* 자바스크립트 함수는 camelCase를 사용한다.
### 파일
* 자바스크립트 파일명은 camelCase를 사용한다.

### 주석
* 여러 줄로 이루어진 주석을 사용할 경우 첫 줄과 마지막줄은 /*, */로 한다
* 주석은 필요에 따라 다음의 머리말 중 하나를 택일한다.
    * TODO: 추후 작업이 필요한 코드
    * HELP: 추후 코드 리뷰 등에서 팀원과 논의가 필요한 코드
    * HACK: 임시로 해결한 코드. 핵을 왜 사용했는지 정보가 있어야 하며, 더 나은 방법으로 해결할 수 있음을 뜻한다.
    * XXX: 코드에 문제가 있어 가능한 빨리 수정되어야 함을 의미한다.

## Git을 통한 협업 규칙
git branch, 이슈 관리, 커밋
### git branch
* 기본 규칙은 [우아한 형제들의 Git-flow 전략](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)을 따른다.
### 이슈 관리
* 주차별로 Git Project를 생성하고, 기능별로 Git issue를 등록한다.
### 커밋 규칙
커밋 규칙은 [해당 블로그](https://velog.io/@recordboy/깃-커밋-메시지-컨벤션Git-Commit-Message-Convention)를 참고하였다.   
깃 커밋은 기본적으로 한글로 작성한다.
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
    * 머지(MERGE): 해당 커밋이 머지를 위해서 수행된 경우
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
* PR에 대한 comment는 데일리 스크럼 전인 10시까지 작성한다.
* PR 제목은 캠퍼 아이디와 PR에 대한 요약으로 구성한다. ex) [J000] 제목
* PR 내용은 작업한 기능을 리스트 형식으로 작성한다.
* 다음날 데일리스크럼 시간에 다함께 PR을 살펴보고 merge한다.
