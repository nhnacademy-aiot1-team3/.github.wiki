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

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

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

### Request

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations/members-without/me
 -H "Content-Type": "application/json"
 -H "X-USER-ID": "testId2"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organization/members-without/meme |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| X-USER-ID | String | 필수 | userId |

### Response
\
&nbsp;
**성공 시**
```json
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

\
&nbsp;
**없는 멤버일 때**

```json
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

### Request

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations/members/{memberId} \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations/members/{memberId} |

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
**성공 시**

```json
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

\
&nbsp;
**없는 멤버일 때**

```json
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

### Request

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations/member \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json" \
 -H "X-USER-ID": "testId2"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations/member |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |
| X-USER-ID | String | 필수 | userId |

### Response
\
&nbsp;
**성공 시**
```json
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
\
&nbsp;
**없는 멤버일 때**

```json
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

### Request

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations{organizationId}/members/state?state={state}&role={roleName} \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations/{organizationId}/members/state?state={state}&role={roleName} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

\
&nbsp;
**Request Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| organizationId | Long | 필수 | 조직 ID |
| stateId | Integer | 필수 | 상태 ID |
| roleName | String | 필수 | 권한명 |

### Response
\
&nbsp;
**성공 시**

```json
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

\
&nbsp;
**없는 역할 입력 시**

```json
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

### Request

```bash
curl -X POST http://{SERVER_URL}/api/account/organizations/{organizationId}/members \
 -H "Content-Type": "application/json" \
 -H "X-USER-ID": "testId3"
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/account/organizations/{organizationId}/members |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| X-USER-ID | String | 필수 | userId |

\
&nbsp;
**Request Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| organizationId | Long | 필수 | 조직 ID |

### Response

\
&nbsp;
**성공 시**
```json
{
  "message": "success"
}
```

\
&nbsp;
**이미 신청되었을 때**

```json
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
\
&nbsp;
**없는 멤버일 때**

```json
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
\
&nbsp;
**없는 조직일 때**

```json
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

### Request

```bash
curl -X PUT http://{SERVER_URL}/api/account/organizations/{organizationId}/members/{memberId}?state={state} \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | /api/account/organizations/{organizationId}/members/{memberId}?state={state} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

\
&nbsp;
**Request Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| organizationId | Long | 필수 | 조직 ID |
| memberId | String | 필수 | 맴버 ID |
| stateId | Integer | 필수 | 상태 ID |

### Response

\
&nbsp;
**성공 시**
```json
{
  "message": "success"
}
```

\
&nbsp;
**없는 멤버일 때**

```json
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
\
&nbsp;
**없는 조직일 때**

```json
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

\
&nbsp;
**MemberOrgs에 없을 때**

```json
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

### Request

```bash
curl -X DELETE http://{SERVER_URL}/api/account/organizations/{organizationId}/members/{memberId} \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | /api/account/organizations/{organizationId}/members/{memberId} |  |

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
**성공 시**
```json
{
  "message": "success"
}
```

\
&nbsp;
**없는 조직일 때**

```json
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

\
&nbsp;
**없는 멤버일 때**

```json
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

\
&nbsp;
**해당 조직에 없는 멤버일 때**

```json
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