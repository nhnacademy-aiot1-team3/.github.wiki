- notification(공지사항)
- GetNotifications (모든 공지사항 들고오기)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/account/notifications/{notificationId} | ?id=123&pw=1234 |
- Request

```jsx
GET localhost:8090/api/account/notifications
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:37:24 GMT

[
  {
    "notificationId": 2,
    "title": "DDDDD",
    "author": "admin",
    "date": "2024-05-13T10:30:46"
  },
  {
    "notificationId": 3,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:34:39"
  },
  {
    "notificationId": 4,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:36:09"
  },
  {
    "notificationId": 5,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:36:49"
  }
]

```

- Error Response → X

- GetNotification (특정 공지사항 들고오기)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/account/notifications/{notificationId} |  |
- Request

```jsx
GET localhost:8090/api/account/notifications/1
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:40:21 GMT

{
  "notificationId": 3,
  "title": "ㅇㅇㅇㅇ",
  "contents": null,
  "date": "2024-05-13T10:34:39",
  "memberId": "admin",
  "file": null
}
```

- Error Response -  404

없는 공지사항 - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:41:50 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:41:50.159962161"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```

- PostNotification (공지사항 추가)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/account/notifications |  |
- Request

```jsx
POST localhost:8090/api/account/notifications
Content-Type: application/json
Accept: application/json
X-USER-ID: admin

{
  "title": "ㅇㅇㅇㅇ",
  "content": "DDDDD",
  "file": null
}
```

- Response body - 200

```jsx
HTTP/1.1 201 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:34:38 GMT

{
  "message": "success"
}
```

- Error Response - 404

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:33:16 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-13T10:33:16.970889477"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```


- PutNotification (기존 공지사항 수정)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | PUT | /api/account/notifications/{notificationId} |  |
- Request

```jsx
PUT localhost:8090/api/account/notifications/2
Content-Type: application/json
Accept: application/json
X-USER-ID: admin

{
  "title": "",
  "content": "",
  "file": null
}
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:49:02 GMT

{
  "message": "success"
}
```

- Error Response - 404, 404

404 - 없는 공지사항

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:46:15 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:46:15.887903484"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:46:57 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-13T10:46:57.257047508"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```


- DeleteNotification(공지사항 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | DELETE | /api/account/notifications/{notificationId} |  |
- Request

```jsx
DELETE localhost:8090/api/account/notifications/1
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:53:58 GMT

{
  "message": "success"
}
```

- Error Response - 404

404 - 없는 공지사항

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:53:10 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:53:10.930780119"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```