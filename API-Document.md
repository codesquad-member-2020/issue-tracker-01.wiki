# Issue Tracker API

## 이슈 목록 화면 API

![이슈 목록 화면](https://i.imgur.com/lFzbTeQ.png)

- 오픈 상태의 이슈만 보여주는 게 기본 상태이다.
- 제목, 마일스톤, 레이블, 이슈 번호, 이슈 작성 시간, 작성자, 담당자를 표시한다. 해당 값이 없으면 보여주지 않아도 된다.
    - 제목, 이슈 번호, 이슈 작성 시간, 작성자는 아마도 기본적으로 값이 들어갈 것 같습니다~

요청시
최초 요청 url: `api/issues`

요청에 query string으로 옵션을 줄 수 있다.
필터 옵션의 종류

`?q=BE&is=open&author=ksundong`

q는 아직 검색 안됨

| option    | value                                 |
| --------- | ------------------------------------- |
| is        | open/close/NULL                       |
| author    | userId                                |
| label     | label title, label title, label title |
| milestone | milestone title                       |
| assignee  | userId                                |

응답:
```json
{
  "issues": [
  {
    "issueNumber": 0,
    "isOpened": true,
    "title": "string",
    "author": {
      "id": 0,
      "userId": "ksundong",
      "profileImage": "http://~"
    },
    "labels": [
      {
        "id": 0,
        "title": "string",
        "color": "string",
      },
    ],
    "milestone": {
      "id": 0,
      "title": "string"
    },
    "assignees": [
      {
        "id": 0,
        "userId": "ksundong",
        "profileImage": "http://~"
      },
      {
        "id": 1,
        "userId": "haveagood",
        "profileImage": "http://~"
      }
    ],
    "createdAt": "string",
  },
    
  ]
}
```