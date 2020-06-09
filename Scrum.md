# Github Issue Tracker 1팀

## Member

| Class | Nickname                       |
| ----- | ----------------------------- |
| BE    | [🚌 Alex][alex], [🐱 Dion][dion] |
| FE    | [🦄 Reese][reese]               |

## 1주차

<details markdown="1">
<summary>20.06.08 일일 스크럼 & 팀빌딩</summary>

## Ground Rule

### ⏰ TimeRule

- 오전 11시 스크럼 **Google Meet**을 사용, **HackMD** 사용
  - 컨디션, 하루 목표, 어제 공유했던 사항 회고를 한다.
  - 고민거리(개발에 관련되지 않은 사항도 👌)
- **스크럼 마스터**를 매일 매일 돌아가면서 한다. (리즈-디온-알렉스)
  - 스크럼 마스터는 스크럼을 주도한다.
  - 스크럼 마스터는 meet Link를 공유해준다.
  - 스크럼 마스터는 스크럼 내용을 정리해서 github Wiki에 업로드한다.

### 🎄 브랜치 관리 & 📝커밋 관리

- Branch의 이름과 Commit의 이름은 항상 GitHub의 이슈번호로 시작합니다.
- FE(Front End) / BE(Back End)

#### 🎄 브랜치 관리

- Branch: feature/[ClassName]-#{Issue No.}
  > e.g. feature/BE-#1

---

- master: 배포용 브랜치
- dev: 개발 브랜치(Default)
- 이슈 단위로 개발한다.
- 개발 완료 후, 작업하던 브랜치에서 개발 브랜치(dev)로 PR를 생성한다.
- BE는 PR시 상대방은 reviewer에 할당하고, 할당받은 사람은 해당 PR을 확인 후, merge 한다.
- dev 브랜치로 merge 될 때, PR Body에서 해당하는 issue를 닫아준다.
  > e.g. Resolve #1, Closed #1 ...
- review를 위해 리뷰 브랜치를 생성한다.
  > e.g. FE-review-phase1
- 각자 클래스별 기능 개발 브랜치를 따로 두어서 리뷰어의 리뷰 를 잘 받는다.
  > e.g. dev-FE-phase1
 
#### 📝 커밋 관리

- Commit: [ClassName]-#{Issue No.} type: 커밋내용
  > e.g. BE-#1 feat: 새로운 기능 추가

  | 타입 | 설명 |
  |--|--|
  |feat|새로운 기능 추가|
  |fix|버그 수정|
  |docs|문서 수정|
  |refactor|코드 리팩토링|
  |style|코드 포맷팅 (코드 변경이 없는 경우)|
  |test|테스트 코드 작성|
  |chore|소스 코드를 건들지 않는 작업(빌드 업무 수정)|

### 기능 개발

#### 🚀 Milestone

- 각 주차별로 Phase-{weeknum}을 붙여서 Milestone을 정의한다.
- 주의 시작에 간단하게 Milestone을 정의한다.

#### ✅ Issue Template

  ```
  ---
  name: "FE 피쳐 개발 이슈 템플릿"
  about: FE 피쳐 개발 이슈 템플릿
  title: "[FE] Title"
  labels: "FE"
  assignees: "reesekimm"
  ---

  ## 기능

  - [ ] 세부 기능 내역 1
  - [ ] 세부 기능 내역 2
  - [ ] 세부 기능 내역 3
  ```

#### ✅ PR Template

```
Fixes # (issue)

## 설명

변경사항이나 고쳐진 이슈에 대한 요약을 포함해주세요.
왜 고쳤는지에 대한 정보를 포함해주세요.
이 변경사항에 필요한 의존성 목록을 작성해주세요.

## 작업 유형

- [ ] 신규 기능 추가
- [ ] 버그 수정
- [ ] 관련 문서 업데이트 필요

## 체크리스트

- [ ] 이 PR의 코드들이 이 프로젝트의 스타일 가이드를 준수했는가?
- [ ] 내 코드에 대한 자기 검토가 되었는가?
- [ ] 이해하기 힘든 부분의 코드에 주석이 작성되었는가?
- [ ] 변경사항에 대한 문서를 작성하였는가?
- [ ] 변경사항이 새로운 경고를 만들어내지 않았는가?
- [ ] 변경사항이 효과적이거나 동작이 작동한다는 것을 보증하는 테스트를 추가하였는가?
- [ ] 새로운 테스트와 기존의 테스트가 변경사항에 대해 만족하는가?
```

### 🚌 Alex

- 오늘 할 일
    - 프로젝트에 관련된 내용 파악
    - 오늘 2시에 백엔드 수업이 있어서 수업 들어야할것 같습니다.
    - 프로젝트 진행 방향 논의
- 컨디션
    - 매우 피곤합니다.
- 고민거리
    - 마지막 프로젝트인데 어떻게 진행해야 할까?
    - 빡신거보다 재밌는게 좋아요... Dion....
    - 듣기로는 Dion이 마지막프로젝트에 칼을 갈고 오셨다는 이야기를....

### 🐱 Dion

- 오늘 할 일
    - 백엔드 프로젝트 어떻게 진행할지 Alex랑 의논
        - 마일스톤 작성
        - 기술스택 관련 논의
    - 2시에 백엔드 수업
    - 프로젝트 환경설정
- 컨디션
    - 조금 졸려요.
- 고민거리
    - Alex를 어떻게 하면 효과적으로 써먹을 수 있을지...
    - 알렉스 힘내요... 화이팅!!

### 🦄 Reese

- 오늘 할 일
    - 기획서 분석 후
       - [tasklist](https://docs.google.com/spreadsheets/d/1U-_ApHx159JGWFy9P9KViVSK9zQEAFZmE7JAQ2qmW0c/edit#gid=0) 작성
       - 1주차 issue생성 및 milestone 작성
    - 사용 기술 스택 선정 및 학습 (Redux 도입해보고 싶어요)
- 컨디션
    - 나른한 느낌이 있긴 하지만 좋은 편입니다.
- 고민거리
    - 마지막 프로젝트인 만큼 유종의 미를 거두고 싶어요. 집중해서 해봐야겠습니다!

</details>



<details markdown="1">
<summary>20.06.09 일일 스크럼</summary>

## ⭐️ Scrum Master: 🦄 Reese

### 🚌 Alex

- 어제 한 일
    - 백엔드 프로젝트 진행 방향 Dion과 상의하여 결정
    - 기획서 요구사항 파악 및 프로젝트 마일스톤 설정
- 오늘 할 일
    - 로그인 기능 구현 (일단은 Github OAuth 연동만)
- 컨디션
    - 보통
- 고민거리
    - 헬스 다시 시작했음! 꾸준히 할 수 있었으면...
    - 롤 다시 열심히하는중인데... 줄였으면...
    - 마지막 프로젝트 지치지 않고 진행했으면 좋겠다 (너무 너무 더워요)

### 🐱 Dion

- 어제 한 일
    - 백엔드 프로젝트 어떻게 진행할지 Alex랑 의논하기
    - Jenkins 데스크톱에 설치하고 사용해보기
    - 스프링 프로젝트 초기화
- 오늘 할 일
    - 써니랑 맥북 프로 서비스센터 가기
    - C4 Model 작성
    - Mock API 뭐 만들지 정하기
    - DB ERD 작성
    - Alex의 로그인 기능 검토
    - 개인적인 할 일
- 컨디션
    - 날씨가 많이 더워서 힘드네요! 다들 건강조심하세요~
- 고민거리
    - elastic search를 써먹어보고 싶네요!

### 🦄 Reese

- 어제 한 일
    - 기획서 분석 및 TaskList 작성
    - 이번주에 할 일 Issue 생성 & 관련 자료 리서치
- 오늘 할 일
    - TaskList 토대로 팀원들과 api 논의
    - Redux, Redux middleware 학습
    - 이번주 milestone 구체화하기
- 컨디션
    - 조금 피곤합니당.
    - 이제 정말 여름인가부다!! 벌써?..
- 고민거리
    - 오랜기간 운동을 안하다가 시작해서 그런가 운동 한 번 하면 다음날이 힘드네요ㅋㅋㅋ 운동하는 습관 만들어야겠습니다.

</details>

<details markdown="1">
<summary>20.06.10 일일 스크럼</summary>

## ⭐️ Scrum Master: 🐱 Dion

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.11 일일 스크럼</summary>

## ⭐️ Scrum Master: 🚌 Alex

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.12 일일 스크럼</summary>

## ⭐️ Scrum Master: 🦄 Reese

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

## 2주차

<details markdown="1">
<summary>20.06.15 일일 스크럼</summary>

## ⭐️ Scrum Master: 🐱 Dion

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.16 일일 스크럼</summary>

## ⭐️ Scrum Master: 🚌 Alex

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.17 일일 스크럼</summary>

## ⭐️ Scrum Master: 🦄 Reese

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.18 일일 스크럼</summary>

## ⭐️ Scrum Master: 🐱 Dion

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.19 일일 스크럼</summary>

## ⭐️ Scrum Master: 🚌 Alex

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

## 3주차

<details markdown="1">
<summary>20.06.22 일일 스크럼</summary>

## ⭐️ Scrum Master: 🦄 Reese

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.23 일일 스크럼</summary>

## ⭐️ Scrum Master: 🐱 Dion

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.24 일일 스크럼</summary>

## ⭐️ Scrum Master: 🚌 Alex

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.25 일일 스크럼</summary>

## ⭐️ Scrum Master: 🦄 Reese

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

<details markdown="1">
<summary>20.06.26 일일 스크럼</summary>

## ⭐️ Scrum Master: 🐱 Dion

### 🚌 Alex

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🐱 Dion

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

### 🦄 Reese

- 어제 한 일
- 오늘 할 일
- 컨디션
- 고민거리

</details>

[alex]: https://github.com/haveagood
[reese]: https://github.com/reesekimm
[dion]: https://github.com/ksundong
