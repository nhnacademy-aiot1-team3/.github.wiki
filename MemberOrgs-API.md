# MemberOrgs
- 조직 멤버 맵핑 담당하는 API입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [member가 조직에 속해있는가 & 상태가 approve 상태인가 확인](#member가-조직에-속해있는가-&-상태가-approve-상태인가-확인) | member가 조직에 속해있는가 & 상태가 approve 상태인가 확인합니다. |
| 정보 조회 | [상태 상관 없이 본인이 속한 조직을 제외한 조직 다 들고오기](#상태-상관-없이-본인이-속한-조직을-제외한-조직-다-들고오기) | 상태 상관 없이 본인이 속한 조직을 제외한 조직 다 들고옵니다. |
| 정보 조회 | [멤버가 속한 조직 리스트 들고오기](#멤버가-속한-조직-리스트-들고오기) | 멤버가 속한 조직 리스트 들고옵니다. |
| 정보 조회 | [본인이 속한 조직 리스트 들고오기](#본인이-속한-조직-리스트-들고오기) | 본인이 속한 조직 리스트 들고옵니다. |
| 정보 조회 | [state와 role에 따른 멤버 들고오기](#state와-role에-따른-멤버-들고오기) | state와 role에 따른 멤버 들고옵니다. |
| 정보 생성 | [조직 - 멤버 매핑 추가](#조직---멤버-매핑-추가) | 조직 - 멤버 매핑 추가합니다. |
| 정보 수정 | [MemberOrgs의 state 변경](#MemberOrgs의-state-변경) | MemberOrgs의 state 변경합니다. |
| 정보 삭제 | [조직 멤버 매핑 삭제](#조직-멤버-매핑-삭제) | 조직 멤버 매핑 삭제합니다. |

<details>
<summary><h2>member가 조직에 속해있는가 & 상태가 approve 상태인가 확인</h2></summary>
member가 조직에 속해있는가 & 상태가 approve 상태인가 확인합니다.

### Request

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations/{organizationId}/members/{memberId} \
 -H "Content-Type": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations/{organizationId}/members/{memberId} |

### Response

\
&nbsp;
**member가 organization에 속해있음 & 상태가 approve 상태일 때**

```bash
HTTP/1.1 200 
Content-Length: 0
Date: Fri, 10 May 2024 05:05:28 GMT

<Response body is empty>
```

\
&nbsp;
**없는 멤버 조회할 때**

```json
{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T09:24:05.332813485"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```

\
&nbsp;
**해당 조직에 멤버가 조회되지 않을 때**

```json
{
  "header": {
    "resultCode": 404,
    "resultMessage": "해당 조직에 멤버가 없습니다",
    "localDateTime": "2024-05-08T09:22:25.661456863"
  },
  "body": {
    "message": "해당 조직에 멤버가 없습니다"
  }
}
```
\
&nbsp;
**member가 organization에 속해있지 않음**

```bash
HTTP/1.1 403 
Content-Length: 0
Date: Fri, 10 May 2024 05:14:38 GMT

<Response body is empty>
```

\
&nbsp;
**상태가 wait 상태일 때**

```bash
HTTP/1.1 401 
Content-Length: 0
Date: Fri, 10 May 2024 05:14:02 GMT

<Response body is empty>
```
</details>

<details>
<summary><h2>상태 상관 없이 본인이 속한 조직을 제외한 조직 다 들고오기</h2></summary>
상태 상관 없이 본인이 속한 조직을 제외한 조직 다 들고옵니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organization/members-without/meme |  |
- Request

```jsx
GET localhost:8090/api/account/organizations/members-without/me
Content-Type: application/json
X-USER-ID: testId2
```

- Response - 200 (List 형태)

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 01:26:49 GMT

[
  {
    "organizationId": 3,
    "organizationName": "nhn 제주"
  },
  {
    "organizationId": 10,
    "organizationName": "nhn 대전"
  },
  {
    "organizationId": 13,
    "organizationName": "nhn 김해"
  },
  {
    "organizationId": 14,
    "organizationName": "nhn ;ljh,"
  },
  {
    "organizationId": 15,
    "organizationName": "nhn 김해22"
  },
  {
    "organizationId": 20,
    "organizationName": "nhn sdfsg"
  },
  {
    "organizationId": 21,
    "organizationName": "nhn 김해22"
  },
  {
    "organizationId": 22,
    "organizationName": "nhn 김해22"
  }
]
```

- Error Response - 404

없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 02:28:59 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T11:28:59.765170774"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```
</details>

<details>
<summary><h2>멤버가 속한 조직 리스트 들고오기</h2></summary>
멤버가 속한 조직 리스트 들고옵니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations/members/{memberId} |  |
- Request

```jsx
GET localhost:8090/api/account/organizations/members/testId2
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 14 May 2024 05:00:55 GMT

[
  {
    "state": 1,
    "roleName": "ROLE_OWNER",
    "organizationId": 1,
    "organizationName": "nhn 김해"
  },
  {
    "state": 2,
    "roleName": "ROLE_OWNER",
    "organizationId": 2,
    "organizationName": "nhn 대전"
  },
  {
    "state": 1,
    "roleName": "ROLE_OWNER",
    "organizationId": 3,
    "organizationName": "nhn 대구"
  
```

- Error Response - 404

없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 02:28:59 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T11:28:59.765170774"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```
</details>

<details>
<summary><h2>본인이 속한 조직 리스트 들고오기</h2></summary>
본인이 속한 조직 리스트 들고옵니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations/member |  |
- Request

```jsx
GET localhost:8090/api/account/organizations/members/testId2
Content-Type: application/json
Accept: application/json
X-USER-ID: testId2
```

- Response body - 200

```jsx
HTTP/1.1 200 
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 14 May 2024 05:00:55 GMT

[
  {
    "state": 1,
    "roleName": "ROLE_OWNER",
    "organizationId": 1,
    "organizationName": "nhn 김해"
  },
  {
    "state": 2,
    "roleName": "ROLE_OWNER",
    "organizationId": 2,
    "organizationName": "nhn 대전"
  },
  {
    "state": 1,
    "roleName": "ROLE_OWNER",
    "organizationId": 3,
    "organizationName": "nhn 대구"
  
```

- Error Response - 404

없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 02:28:59 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T11:28:59.765170774"
  },
  "body": {
    "message": "조회한 멤버가 없습니다.

```
</details>

<details>
<summary><h2>state와 role에 따른 멤버 들고오기</h2></summary>
state와 role에 따른 멤버 들고옵니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations/{organizationId}/members/state | ?state={state}&role={roleName} |
- Request

```jsx
GET localhost:8090/api/account/organizations/1/members/state?state=2&role=ROLE_OWNER
Content-Type: application/json
Accept: application/json
```

- Response body - 200 (id, email, roleNumber, state)

```jsx
HTTP/1.1 200 
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 14 May 2024 05:05:53 GMT

[
  {
    "memberId": "owner",
    "memberEmail": "test@test.com",
    "roleName": "ROLE_OWNER",
    "state": 2
  },
  {
    "memberId": "admin",
    "memberEmail": "test@test.com",
    "roleName": "ROLE_OWNER",
    "state": 2
  },
  {
    "memberId": "viewer",
    "memberEmail": "test@test.com",
    "roleName": "ROLE_OWNER",
    "state": 2
  }
]
```

- Error Response - 404

없는 역할 입력

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 05:22:32 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "역할을 찾을 수 없습니다.",
    "localDateTime": "2024-05-08T14:22:32.973275007"
  },
  "body": {
    "message": "역할을 찾을 수 없습니다."
  }
}
```
</details>

<details>
<summary><h2>조직 - 멤버 매핑 추가</h2></summary>
조직 - 멤버 매핑 추가합니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/account/organizations/{organizationId}/members |  |
- Request Header

```jsx
POST localhost:8090/api/account/organizations/1/members
Content-Type: application/json
X-USER-ID: testId3
```

- Request Body - X
- Response body - 201

```jsx
HTTP/1.1 201 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 01 May 2024 08:47:14 GMT

{
  "message": "success"
}
```

- Error Response - 400

400 - 이미 신청되었음

```jsx
HTTP/1.1 400 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 06:49:55 GMT
Connection: close

{
  "header": {
    "resultCode": 400,
    "resultMessage": "이미 신청되었습니다",
    "localDateTime": "2024-05-08T15:49:55.354166002"
  },
  "body": {
    "message": "이미 신청되었습니다"
  }
}
```

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 06:53:34 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T15:53:34.938476814"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```

404 - 없는 조직

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 06:54:56 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-08T15:54:56.932473514"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>

<details>
<summary><h2>MemberOrgs의 state 변경</h2></summary>
MemberOrgs의 state 변경합니다.


|  | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/account/organizations/{organizationId}/members/{memberId} | ?state={state} |
- Request Header

```jsx
PUT localhost:8090/api/account/organizations/2/members/testId2?state=2
Content-Type: application/json
Accept: application/json
```

- Request body - X
- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:04:59 GMT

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
Date: Fri, 10 May 2024 05:38:08 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-10T14:38:08.377216"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```

404 -  없는 조직

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 10 May 2024 05:37:52 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-10T14:37:52.748012"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

404 - MemberOrgs에 없음

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:06:41 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "해당 조직에 멤버가 없습니다",
    "localDateTime": "2024-05-08T16:06:41.667081963"
  },
  "body": {
    "message": "해당 조직에 멤버가 없습니다"
  }
}
```
</details>

<details>
<summary><h2>조직 멤버 매핑 삭제</h2></summary>
조직 멤버 매핑 삭제합니다.


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId}/members/{memberId} |  |
- Request Header

```jsx
DELETE localhost:8090/api/account/organizations/1/members/{memberId}
Content-Type: application/json
Accept: application/json
```

- Request body - X
- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:20:43 GMT

{
  "message": "success"
}
```

- Error Response - 404

404 - 없는 조직

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:22:31 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-08T16:22:31.566688123"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}

```

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:24:10 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-08T16:24:10.78420243"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```

404 - 해당 조직에 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 07:25:19 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "해당 조직에 멤버가 없습니다",
    "localDateTime": "2024-05-08T16:25:19.778141071"
  },
  "body": {
    "message": "해당 조직에 멤버가 없습니다"
  }
}
```
</details>