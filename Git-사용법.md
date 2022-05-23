# 1.1. Rules

- 브랜치는 main, release, develop, be-develop, aos-develop 으로 관리한다.

- 협업 시 준수해야 할 규칙은 다음과 같다.

- main, release, develop, be-develop, aos-develop branch 에서의 작업은 원칙적으로 금지한다.
- 자신이 담당한 부분 이외에 다른 팀원이 담당한 부분을 수정할 때는 Slack을 통해 변경 사항을 전달한다.  
- 본인의 Pull Request는 같은 분야 사람과 논의 후에 Merge한다.
- Commit, Push, Merge, Pull Request 등 모든 작업은 앱이 정상적으로 실행되는지 확인 후 수행한다.

## 1.1.1. Git Flow

1. 특정 작업에 대한 이슈를 생성한다.
2. be-develop 혹은 aos-develop에서 feature branch를 생성한다. => ex) feature/login-[이슈번호]
3. Add - Commit - Push - Pull Request - Merge의 과정을 거친다.
4. Merge 중 어려운 점이 있으면 같이 해결하거나 슬랙, zoom(줌)으로 의논한다.
5. 종료된 Issue와 Pull request의 Label과 Project를 관리한다. 


# 1.2. Branch

Branch의 Naming Rule은 1.2.1을 따른다. Branch는 가능한 한 작업단위, 기능단위로 생성한다. 
단, 같은 범위의 기능이라면 같은 브랜치를 사용한다. 예를 들면, 회원가입 기능 구현 시 아이디 중복 체크, 비밀번호 확인, 아이디 유효성 확인 등은 회원가입 하나로 구분한다.

## 1.2.1. Branch Naming Rule

- `main` : 개발이 완료된 산출물이 저장될 공간
- `release` : 배포를 위한 브랜치
- `develop` : feature 브랜치에서 구현된 기능들이 merge될 브랜치
- `feature` : 기능을 개발하는 브랜치, 이슈별/작업별로 브랜치를 생성하여 기능을 개발한다 (`feature/기능설명-이슈번호`)


# 1.3. Issue  

- 작업 시작 전 Issue 생성이 선행되어야 한다.

- 이슈 생성 시 Github 오른편의 Assignee, Label, Project, Linked Pull Requests 를 적용한다. 

- Assignee는 해당 이슈의 담당자, Label에는 담당자를 추가한다. 이슈 관련 작업이 끝나면 Issue를 Close한다.

이슈는 아래 양식으로 탑재한다.

```
## Description

- Google Login API 구현

```

# 1.4. Commit

## 1.4.1. Commit Rule

`<Prefix>: <Description>`

- fix : 버그, 오류 해결
- feat : 새로운 기능 구현
- docs : README나 WIKI 등의 문서 개정
- refactor : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시
- chore : 그 이외의 잡일/ 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등
- ui : 레이아웃 코드만 추가되거나 수정되었을 시
- test : 테스트 코드 추가

## 1.4.2. Commit Example

```
feat: login 작업 추가(#1)

Google API
- 토큰 가져오기

```

# 1.5. Pull Request

Pull Request는 아래 양식으로 요청을 보낸다.

```
## Issue

- close #ISSUE_NUMBER

## Description

- 

## Screenshot

```

# 1.6 Milestone

- 각 화면별로 마일스톤을 생성한다.

- 각 화면에 대한 이슈를 관리할 수 있게 진행한다.

- due to는 최소 기간이 아닌 최대 기간으로 설정해 진행한다.
