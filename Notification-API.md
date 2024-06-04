# Notification API

Notification에 관한 기능 제공
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 일반 설정 생성 | [CreateGeneralConfig](#CreateGeneralConfig) | 일반 설정을 생성합니다. |
| 일반 설정 수정 | [GetGeneralConfig](#GetGeneralConfig) | 일반 설정을 조회합니다. |
| 일반 설정 수정 | [ModifyGeneralConfig](#ModifyGeneralConfig) | 일반 설정을 수정합니다. |
| 일반 설정 수정 | [DeleteGeneralConfig](#DeleteGeneralConfig) | 일반 설정을 삭제합니다. |
| 일반 설정 수정 | [GetGeneralConfigrByOrganizationId](#GetGeneralConfigrByOrganizationId) | 특정 조직의 일반 설정 목록을 조회합니다. |

<details>
<summary> <h2>GetNotifications</h2> </summary>

모든 공지사항을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/notifications \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/notifications |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

### Response

\
&nbsp;
**Response Syntax**

```json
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

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| notificationId | Long | 필수 | 공지사항 아이디 |
| title | Long | 필수 | 제목 |
| author | LocalDateTime | 필수 | 작성자 |
| date | LocalDateTime | 필수 | 작성 날짜 |

</details>

<details>
<summary> <h2>GetNotification</h2> </summary>

특정 공지사항을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/notifications/{notificationId} \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/notifications/{notificationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

### Response

\
&nbsp;
**Response Syntax**

```json
{
  "notificationId": 3,
  "title": "ㅇㅇㅇㅇ",
  "contents": null,
  "date": "2024-05-13T10:34:39",
  "memberId": "admin"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| notificationId | Long | 필수 | 공지사항 아이디 |
| title | Long | 필수 | 제목 |
| contents | String | 필수 X | 내용 |
| date | LocalDateTime | 필수 | 작성 날짜 |
| memberId | String | 필수 | 작성자 아이디 |

### Error

\
&nbsp;
**Error Syntax**

```json
HTTP/1.1 404 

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

</details>

<details>
<summary> <h2>PostNotification</h2> </summary>
공지사항을 추가합니다.

### Request
\
&nbsp;
**Request Syntax**
```bash
curl -X POST http://{SERVER_URL}/api/account/notifications\
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
  -d '{
        "title": "title",
        "content": "content"
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/account/notifications |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Authorization | String | 필수 | 인증 키 |
| Content-Type | String | 필수 | application/json |
| title | String | 필수 | 제목 |
| content | String | 필수 X | 내용물 |

### Response

\
&nbsp;
**Response Syntax**

```json
{
  "message": "success"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| message | Long | 필수 | 성공하면 success를 띄워줌 |

### Error

\
&nbsp;
**Error Syntax**

```json
HTTP/1.1 400 

{
  "header": {
    "resultCode": 102,
    "resultMessage": "존재하지 않습니다."
  },
  "body": {
    "message": null
  }
}

```

</details>
<details>
<summary> <h2>PutNotification</h2> </summary>

공지사항을 수정합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X PUT http://{SERVER_URL}/api/account/notifications/{notificationId}\
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
  -d'{
       "title": "title",
       "contents": "contents"
     }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/account/notifications/{notificationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Authorization | String | 필수 | 인증 키 |
| Content-Type | String | 필수 | application/json |
| title | String | 필수 | 제목 |
| content | String | 필수 X | 내용물 |


### Response

\
&nbsp;
**Response Syntax**

```json
{
  "message": "success"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| message | Long | 필수 | 성공하면 success를 띄워줌 |


### Error

\
&nbsp;
**Error Syntax**

```json
HTTP/1.1 404 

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

____________________________
HTTP/1.1 404 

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

</details>

<details>
<summary> <h2>DeleteNotification</h2> </summary>

공지사항을 삭제합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/account/notifications/{notificationId} \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/account/notifications/{notificationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
### Response

\
&nbsp;
**Response Syntax**

```json
{
  "message": "success"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| message | Long | 필수 | 성공하면 success를 띄워줌 |

### Error

\
&nbsp;
**Error Syntax**

```json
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

</details>
