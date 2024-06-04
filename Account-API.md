# Account API

- 사용자의 정보 생성, 조회, 수정, 삭제하는 기능을 제공합니다.
- 멤버 관리 기능을 가진 API입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [사용자 조회](#사용자-조회) | 특정한 사용자를 조회합니다. |
| 정보 생성 | [사용자 생성](#사용자-생성) | 사용자를 생성합니다. |
| 정보 조회 | [모든 멤버 조회](#모든-멤버-조회) | 모든 멤버 조회합니다. |
| 정보 조회 | [roleId, stateId에 맞는 멤버 조회](#roleId,-stateId에-맞는-멤버-조회) | roleId, stateId 에 맞는 멤버 조회합니다. |

<details>
<summary><h2>사용자 조회</h2></summary>

특정한 사용자를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/member/{memberId}
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/member/{memberId} |

### Response

\
&nbsp;
**Response Syntax**

```json
{
   "id" : "shane",
   "password" : "shaneiscool"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| id | String | 필수 | 사용자 아이디 |
| password | String | 필수 | 사용자 비밀번호 |

</details>

<details>
<summary><h2>사용자 생성</h2></summary>

사용자를 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/account/member/register \
  -H "Content-Type: application/json" \
  -d '{ 
      	"id": "shane", 
        "password": "shaneiscool" 
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/account/member/register |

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
   "id" : "shane",
   "password" : "shaneiscool"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| id | String | 필수 | 사용자 아이디 |
| password | String | 필수 | 사용자 비밀번호 |

</details>


<details>
<summary><h2>모든 멤버 조회</h2></summary>
모든 멤버 조회합니다.

### Request

\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/member/list \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/member/list |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response

\
&nbsp;
**Response Syntax**

```bash
[ 
 {
  "number" : 1,
  "lastLoginDateTime" : "2024-05-10T10:25:34.6783",
  "email" : "test1@email.com",
  "id" : "test1",
  "role" : "ROLE_ADMIN",
  "state" : "ACTIVE"
 }, {
  "number" : 2,
  "lastLoginDateTime" : "2024-05-10T10:25:34.678324",
  "email" : "test2@email.com",
  "id" : "test2",
  "role" : "ROLE_OWNER",
  "state" : "PAUSE"
 }, {
  "number" : 3,
  "lastLoginDateTime" : "2024-05-10T10:25:34.678328",
  "email" : "test3@email.com",
  "id" : "test3",
  "role" : "ROLE_VIEWER",
  "state" : "QUIT"
 }
]
```
\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| number | Number | 필수 | 멤버 번호 |
| id | String | 필수 | 멤버 ID |
| email | String | 필수 | 멤버 이메일 |
| role | String | 필수 | 멤버 역할 |
| state | String | 필수 | 멤버 상태 |
| lastLoginDateTime | String | 필수 | 마지막 로그인 일시 |

</details>

<details>
<summary><h2>roleId, stateId에 맞는 멤버 조회</h2></summary>
roleId, stateId에 맞는 멤버 조회합니다.

### Request

**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/member/list?roleId=2&stateId=1 \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/member/list |

**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

**Request Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| roleId | Integer | 필수 | 권한 ID |
| stateId | Integer | 필수 | 상태 ID |

### Response

```bash
[
 {
  "number" : 2,
  "lastLoginDateTime" : "2024-05-10T14:03:55.035135",
  "email" : "test2@email.com",
  "id" : "test2",
  "role" : "ROLE_OWNER",
  "state" : "WAIT"
 }, {
  "number" : 5,
  "lastLoginDateTime" : "2024-05-10T14:03:55.035147",
  "email" : "test5@email.com",
  "id" : "test5",
  "role" : "ROLE_OWNER",
  "state" : "WAIT"
 }
]
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| number | Number | 필수 | 멤버 번호 |
| id | String | 필수 | 멤버 ID |
| email | String | 필수 | 멤버 이메일 |
| role | String | 필수 | 멤버 역할 |
| state | String | 필수 | 멤버 상태 |
| lastLoginDateTime | String | 필수 | 마지막 로그인 일시 |

</details>


<details>
<summary><h2>modifyMember(멤버 권한 변경 - 성공)</h2></summary>
멤버 권한 변경 - 성공

|  | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/account/member/modify/state |  |
- Request

```bash
PUT /api/account/member/modify/state HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 44
Host: localhost:8080

{ 
  "memberId" : "test11",
  "stateId" : 1
}
```

| Path | Type | Description |
| --- | --- | --- |
| memberId | String | 멤버 ID |
| stateId | Number | 상태 ID |
- Response

```bash
HTTP/1.1 200 OK
```
</details>

<details>
<summary><h2>modifyMember(멤버 권한 변경 - 실패)</h2></summary>

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/account/member/modify/state |  |
- Request

```bash
PUT /api/account/member/modify/state HTTP/1.1
Content-Type: application/json;charset=UTF-8
Content-Length: 47
Host: localhost:8080

{
  "memberId" : "NOT_FOUND",
  "stateId" : 1
}
```

| Path | Type | Description |
| --- | --- | --- |
| memberId | String | 멤버 ID |
| stateId | Number | 상태 ID |
- Response

```bash
HTTP/1.1 404 Not Found
Content-Type: application/json
Content-Length: 226

{
  "header" : {
    "resultCode" : 404,
    "resultMessage" : "조회한 멤버가 없습니다.",
    "localDateTime" : "2024-05-10T15:17:28.637876"
  },
  "body" : {
    "message" : "조회한 멤버가 없습니다."
  }
}
```

| Path | Type | Description |
| --- | --- | --- |
| header.resultCode | Number | 결과 코드 |
| header.resultMessage | String | 결과 메시지 |
| header.localDateTime | String | 요청 시간 |
| body.message | String | 실패 메시지 |

</details>