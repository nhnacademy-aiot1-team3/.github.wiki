# Auth API

사용자 인증, JWT Token 검증 및 발급하는 기능을 제공합니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [Login](#login) | 사용자를 로그인시킵니다. |
| 정보 생성 | [Token 재발급](#token-재발급) | 기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다. |

<details>
<summary> <h2>Login</h2> </summary>

사용자를 로그인시킵니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{ 
      	"id": "shane",
        "password": "shaneiscool"
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/auth/login |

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
  "header": {
    "resultCode": 0,
    "resultMessage": "로그인 성공"
  },
  "body": {
    "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhY2Nlc3MtdG9rZW4iLCJtZW1iZXJJZCI6ImFkbWluIiwicm9sZXMiOlt7ImF1dGhvcml0eSI6IlJPTEVfQURNSU4ifSx7ImF1dGhvcml0eSI6IlJPTEVfQURNSU4xIn1dLCJpYXQiOjE3MTE5NTU3NjQsImV4cCI6MTcxMTk1OTM2NH0.EFT85SJAxdfHVXxDzQh0_8gecrQcavBVLrpHkdzhsQY",
    "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJyZWZyZXNoLXRva2VuIiwibWVtYmVySWQiOiJhZG1pbiIsInJvbGVzIjpbeyJhdXRob3JpdHkiOiJST0xFX0FETUlOIn0seyJhdXRob3JpdHkiOiJST0xFX0FETUlOMSJ9XSwiaWF0IjoxNzExOTU1NzY0LCJleHAiOjE3MTIwNDIxNjR9.btUcpIYDzdzjSiBvXVDeF6bPdH27KKG5y_yHmkeS_e0",
    "accessTokenExpireTime": 1711959365284,
    "refreshTokenExpireTime": 1712042165284
  }
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| header | Object | 필수 | 결과 코드 및 메시지 |
| body | Object | 필수 | access & refresh token과 유효기간 |

</details>

<details>
<summary> <h2>Token 재발급</h2> </summary>
  
기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/auth/token/reissue \
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/auth/token/reissue |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Authorization | String | 필수 | 인증 키 |
| Content-Type | String | 필수 | application/json |

### Response

\
&nbsp;
**Response Syntax**

```json
{
   "header" : {
       "resultCode" : 1,
       "resultMessage" : "토큰 재발급 성공"
   },
   "body" : {
       "accessToken" : "sdjhgfohsadghlhqalhgtlkqiwgfhfksa",
       "refreshToken" : "ksjhdgokhkjsdgjbsdbgiojkaghiiakegheqaogiaegriabheg",
       "accessTokenExpireTime" : 3600000,
       "refreshTokenExpireTime" : 9000000
   }
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| header | Object | 필수 | 결과 코드 및 메시지 |
| body | Object | 필수 | access & refresh token과 유효기간 |

</details>

***

# Account API

사용자의 정보 생성, 조회, 수정, 삭제하는 기능을 제공합니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [사용자 조회](#사용자-조회) | 특정한 사용자를 조회합니다. |
| 정보 생성 | [사용자 생성](#사용자-생성) | 사용자를 생성합니다. |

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

***

# AI API

머신러닝 모델을 사용하여 온도와 전기 에너지 사용률을 예측하는 데 사용됩니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [온도 예측](#온도-예측) | 과거의 데이터를 통해 미래의 온도 예측값을 반환합니다. |
| 정보 조회 | [전기 에너지 사용률 예측](#전기-에너지-사용률-예측) | 과거의 데이터를 통해 미래의 전기 에너지 사용률 예측값을 반환합니다. |

<details>
<summary><h2>온도 예측</h2></summary>

이 엔드포인트는 주어진 날짜와 시간의 온도를 예측합니다. 요청은 JSON 형식으로 온도 예측에 필요한 날짜와 과거의 온도 값을 전달해야 합니다. 응답은 JSON 형식으로 예측된 온도 값을 반환합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/predict/temp \
  -H "Content-Type: application/json" \
  -d '{ 
      	"dates": ["2024-05-03 00:00:00","2024-05-03 01:00:00","2024-05-03 02:00:00","2024-05-03 03:00:00", "2024-05-03 04:00:00"], 
        "values": [23.0, 24.1, 24.57, 24.5, 25.2] 
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/predict/temp |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

\
&nbsp;
**Request Body Parameters**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| dates | Array of Strings | 필수 | 예측하려는 각 날짜와 시간 |
| values | Array of Floats | 필수 | 해당 날짜 및 시간에 대한 최근의 과거 온도 값<br>(예: 하루 24시간의 데이터이면, 5월 7일의 과거 데이터는 5월 6일의 데이터이다.<br>만약 7일치 데이터이면, 5월 7일 12시의 과거 온도값은 4월 30일 12시의 온도값이 된다) |

### Response

\
&nbsp;
**Response Syntax**

```json
{
   "prediction" : [24.955801661513043,24.375485634091106, 25.457475124354334, 24.475567098781, 25.98459687901]
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| prediction | Array of Floats | 필수 | 예측된 미래 온도 예측값 |

</details>

<details>
<summary><h2>전기 에너지 사용률 예측</h2></summary>

이 엔드포인트는 주어진 날짜의 전기 에너지 사용률을 예측합니다. 요청은 JSON 형식으로 전기 에너지 예측에 필요한 날짜와 전기 에너지 값을 전달해야 합니다. 응답은 JSON 형식으로 예측된 전기 에너지 값을 반환합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/predict/elect \
  -H "Content-Type: application/json" \
  -d '{ 
      	"dates": ["2024-05-03 00:00:00","2024-05-03 01:00:00","2024-05-03 02:00:00","2024-05-03 03:00:00", "2024-05-03 04:00:00"], 
        "values": [71.0, 72.1, 68.8, 58.07, 65.07] 
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/predict/elect |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

\
&nbsp;
**Request Body Parameters**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| dates | Array of Strings | 필수 | 예측하려는 각 날짜와 시간 |
| values | Array of Floats | 필수 | 해당 날짜 및 시간에 대한 최근의 과거 에너지 값<br>(예: 하루 24시간의 데이터이면, 5월 7일의 과거 데이터는 5월 6일의 데이터이다.<br>만약 7일치 데이터이면, 5월 7일 12시의 과거 값은 4월 30일 12시의 값이 된다) |

### Response

\
&nbsp;
**Response Syntax**

```json
{
   "prediction" : [77.68992783100436, 74.92349872341, 70.873459873485, 64.872345896384513, 90.13473520558284]
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| prediction | Array of Floats | 필수 | 예측된 미래 에너지 예측값 |

</details>

***

# Member API

멤버 관리 기능을 가진 API입니다.

\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [모든 멤버 조회](#모든-멤버-조회) | 모든 멤버 조회합니다. |
| 정보 조회 | [roleId, stateId에 맞는 멤버 조회](#roleId,-stateId에-맞는-멤버-조회) | roleId, stateId 에 맞는 멤버 조회합니다. |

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

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/member/list | ?roleId=2&stateId=1 |
- Request

```bash
GET /api/account/member/list?roleId=2&stateId=1 HTTP/1.1
Content-Type: application/json;charset=UTF-8
Accept: application/json
Host: localhost:8080
```

| Parameter | Description |
| --- | --- |
| roleId | 권한 ID |
| stateId | 상태 ID |
- Response

```bash
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 338

[ {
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
} ]
```

| Path | Type | Description |
| --- | --- | --- |
| [].number | Number | 멤버 번호 |
| [].id | String | 멤버 ID |
| [].email | String | 멤버 이메일 |
| [].role | String | 멤버 역할 |
| [].state | String | 멤버 상태 |
| [].lastLoginDateTime | String | 마지막 로그인 일시 |

</details>

- modifyMember(멤버 권한 변경 - 성공)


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

- modifyMember(멤버 권한 변경 - 실패)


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

---

- organization(조직) - api
- getAllOrganizations (모든 조직 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations |  |
- Request

```jsx
GET localhost:8090/api/account/organizations
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 01 May 2024 09:42:18 GMT

[
  {
    "organizationId": 1,
    "organizationName": "nhn 김해",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 2,
    "organizationName": "nhn김해",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 3,
    "organizationName": "nhn 제주",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 10,
    "organizationName": "nhn 대전",
    "gatewaySn": null,
    "controllerSn": null
  }
]
```

- Error Response - X
- 스샷

![스크린샷 2024-05-10 오전 11.15.31.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.15.31.png)

- getOrganizations (원하는 조직 한개 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations/{organizationId} |  |
- Request

```jsx
GET localhost:8090/api/account/organizations/3
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Thu, 02 May 2024 00:49:11 GMT

{
  "organizationId": 18,
  "organizationName": "nhn num1",
  "gatewaySn": null,
  "controllerSn": null
}
```

- Error Response - 404(조회한 조직이 없을 경우)

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Thu, 02 May 2024 00:44:45 GMT

{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-02T09:44:45.940910067"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

- 스샷

정상

![스크린샷 2024-05-10 오전 11.19.48.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.19.48.png)

실패 - 없는 조직

![스크린샷 2024-05-10 오전 11.19.08.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.19.08.png)

- postOrganization (새로운 조직 생성)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/account/organizations |  |
- Request

```jsx
POST localhost:8090/api/account/organizations
Content-Type: application/json
Accept: application/json

{
  "organizationName": "조직 이름",
  "gatewaySn": "******",
  "controllerSn": "*******"
}
```

- Response  - 201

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

```jsx
HTTP/1.1 400
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 01 May 2024 08:48:13 GMT

{
  "headers": {
    "resultCode": ***,
    "resultMessage": "***********",
    "localDateTime": "2024-05-01T17:48:13.764296321"
  },
  "body": {
    "message": "*********"
  }
}

// 이름이 같을 경우
HEADERS
실패 400
resultMessage : 이미 존재하는 조직입니다

BODY
message : 이미 존재하는 조직입니다
```

- 스샷

정상 저장

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled.png)

error - 사용하려는 이름이 이미 있는 조직

![스크린샷 2024-05-10 오전 11.21.33.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.21.33.png)

- putOrganization (기존 조직 이름만 수정)

이름, gateway SerialNumber, controller SerialNumber를 수정함

→ gateway SerialNumber, controller SerialNumber를 null로 넣을 경우 기존 값 보존

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/account/organizations/{organizationId} |  |
- Request

```jsx
PUT localhost:8090/organizations/{organizationId}
Content-Type: application/json
Accept: application/json

{ 
  "organizationName": "*******"
}
```

- Response body - 200

```jsx
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 01:20:28 GMT
```

- Error Response - 404, 400

조직이 존재하지 X - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 01:21:07 GMT

{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T10:21:07.791874118"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

이미 사용중인 이름으로 바꾸려 할때 - 400

```jsx
HTTP/1.1 400 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 10 May 2024 02:09:11 GMT
Connection: close

{
  "header": {
    "resultCode": 400,
    "resultMessage": "이미 존재하는 조직입니다",
    "localDateTime": "2024-05-10T11:09:11.100654"
  },
  "body": {
    "message": "이미 존재하는 조직입니다"
  }
}
```

- 스샷

성공

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%201.png)

실패 - 없는 조직

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%202.png)

실패 - 이미 사용 중인 이름

![스크린샷 2024-05-10 오전 11.10.37.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.10.37.png)

- deleteOrganization (기존 조직 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId} |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/5
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 10 May 2024 04:24:16 GMT

{
  "message": "success"
}
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 01 May 2024 15:26:16 GMT

{
  "headers": {
    "resultCode": ***,
    "resultMessage": "*************",
    "localDateTime": "2024-05-02T00:26:16.825421034"
  },
  "body": {
    "message": "***************"
  }
}

HEADERS
실패 404
resultMessage : 조회한 조직이 없습니다

BODY
message : 조회한 조직이 없습니다

```

- 스샷

정상

![스크린샷 2024-05-10 오후 1.26.48.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_1.26.48.png)

404

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%203.png)

- serialNumber 수정 (gatewaySn 혹은 controllerSn )


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | PUT | /api/account/organizations/{organizationId}/gatewayAndController |  |
- Request

```jsx
PUT localhost:8090/api/account/organizations/{organizationId}/gatewayAndController
Content-Type: application/json
Accept: application/json

{
  "gatewaySn": "gateway Serial Number",
  "controllerSn": "controller Serial Number"
}
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Date: Fri, 03 May 2024 01:38:51 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 01:39:13 GMT

{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T10:39:13.389052987"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

- 스샷

정상

![스크린샷 2024-05-10 오전 11.26.15.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB_11.26.15.png)

404

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%204.png)

- Gateway 삭제 (gatewaySn 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId}/gateway |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/22/gateway
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 04:54:41 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 04:54:03 GMT

{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T13:54:03.589751718"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

- 스샷

정상

![스크린샷 2024-05-10 오후 2.02.52.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.02.52.png)

404

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%205.png)

- controller 삭제 (controllerSn 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId}/controller |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/22/controller
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 204 
Content-Type: application/json
Date: Fri, 03 May 2024 04:56:10 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 04:56:39 GMT

{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T13:56:39.080637106"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```

- 스샷

정상

![스크린샷 2024-05-10 오후 2.04.03.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.04.03.png)

404

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%206.png)

- MemberOrgs(조직 멤버 맵핑) - api
- booleanMemberOrgs (member가 조직에 속해있는가 & 상태가 approve 상태인가 확인)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/account/organizations/{organizationId}/members/{memberId} |  |
- Request

```jsx
GET localhost:8090/api/account/organizations/1/members/owner
Content-Type: application/json
```

- Response - 200

200 - member가 organization에 속해있음 & 상태가 approve 상태일 때

```jsx
HTTP/1.1 200 
Content-Length: 0
Date: Fri, 10 May 2024 05:05:28 GMT

<Response body is empty>
```

- Error Response - 404, 404

404 - 없는 멤버 조회

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 00:24:05 GMT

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

404 - 해당 조직에 멤버가 조회되지 X

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 08 May 2024 00:24:57 GMT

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

403 - member가 organization에 속해있지 않음

```jsx
HTTP/1.1 403 
Content-Length: 0
Date: Fri, 10 May 2024 05:14:38 GMT

<Response body is empty>
```

401 - 상태가 wait 상태일 때

```jsx
GET http://localhost:8090/api/account/organizations/1/members/testId2

HTTP/1.1 401 
Content-Length: 0
Date: Fri, 10 May 2024 05:14:02 GMT

<Response body is empty>
```

- 스샷

성공 200

![스크린샷 2024-05-10 오후 2.08.33.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.08.33.png)

Error - 없는 조직(404)

![스크린샷 2024-05-10 오후 2.09.08.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.09.08.png)

Error - 없는 멤버(404)

![스크린샷 2024-05-10 오후 2.12.40.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.12.40.png)

Error - member가 organization에 속해있지 않음(403)

![스크린샷 2024-05-10 오후 2.13.26.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.13.26.png)

Error - 상태가 wait 상태일 때(401)

![스크린샷 2024-05-10 오후 2.14.06.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.14.06.png)

- getOrganizationsWithoutMember (상태 상관 없이 본인이 속한 조직을 제외한 조직 다 들고오기)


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

- 스샷

아무 소속도 없을 경우 - 모든 조직 다 나옴

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%207.png)

소속이 있을 경우 해당 소속 제외하고 모든 조직 다 나옴

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%208.png)

없는 멤버

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%209.png)

- getOrganizationsByMember (멤버가 속한 조직 리스트 들고오기)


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

- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2010.png)

없는 멤버

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2011.png)

- getOrganizationsByMe (본인이 속한 조직 리스트 들고오기)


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
    "message": "조회한 멤버가 없습니다."
  }
}
```

- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2012.png)

없는 멤버

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2013.png)

- getMemberByState(state와 role에 따른 멤버 들고오기)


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

- 스샷

정상

![스크린샷 2024-05-14 오후 2.06.01.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-14_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.06.01.png)

없는 역할 제출

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2014.png)

- postMemberOrgs (조직 - 멤버 매핑 추가)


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

- 스샷

정상 저장

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2015.png)

error

400 - 이미 신청됨

![스크린샷 2024-05-10 오후 2.24.58.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.24.58.png)

404 - 없는 멤버

![스크린샷 2024-05-10 오후 2.25.14.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.25.14.png)

404 - 없는 조직 

![스크린샷 2024-05-10 오후 2.25.40.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_2.25.40.png)

- putState(MemberOrgs의 state 변경)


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

- 스샷

성공

![스크린샷 2024-05-10 오후 3.44.23.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.44.23.png)

실패

404 - 없는 멤버

![스크린샷 2024-05-10 오후 3.43.30.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.43.30.png)

404 - 없는 조직

![스크린샷 2024-05-10 오후 3.43.09.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.43.09.png)

404 - 해당 조직에 멤버 없음

![스크린샷 2024-05-10 오후 3.42.45.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.42.45.png)

- deleteOrganization (조직 멤버 매핑 삭제)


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

- 스샷

정상

![스크린샷 2024-05-10 오후 3.48.14.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.48.14.png)

404 - 없는 조직

![스크린샷 2024-05-10 오후 3.48.45.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.48.45.png)

404 - 없는 멤버

![스크린샷 2024-05-10 오후 3.49.26.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.49.26.png)

404 - 해당 조직에 멤버가 없음

![스크린샷 2024-05-10 오후 3.49.54.png](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA_2024-05-10_%25E1%2584%258B%25E1%2585%25A9%25E1%2584%2592%25E1%2585%25AE_3.49.54.png)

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
- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2016.png)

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

- 스샷

성공

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2017.png)

Error - 404 (없는 공지사항)

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2018.png)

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

- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2019.png)

Error - 404

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2020.png)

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

- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2021.png)

404 - 없는 공지사항

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2022.png)

404 - 없는 멤버

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2023.png)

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

- 스샷

정상

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2024.png)

404 - 없는 공지사항

![Untitled](API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%20f3f0835306ad4da4b1954f8da464dbef/Untitled%2025.png)




---

- sensorList(센서리스트) - api (배포예정)
- GetSensorList


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | Get | /api/sensor/sensorList | sensorTypeId=(Integer) |
- Request

```jsx
GET http://localhost:8080/api/sensor/sensorList?sensorTypeId=2
Content-Type: application/json
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 201 

[
  {
    "organizationId": 1,
    "organizationName": "nhnacademy1",
    "place": [
      {
        "placeId": 1,
        "placeName": "class_a",
        "sensors": [
          {
            "sensorSn": "hum03",
            "sensorName": "습도3"
          }
        ]
      },
      {
        "placeId": 2,
        "placeName": "class_b",
        "sensors": [
          {
            "sensorSn": "hum02",
            "sensorName": "습도2"
          }
        ]
      }
    ]
  }
]
```

- Error Response

```jsx

```


- place(장소) - api (배포예정)
- CreatePlace


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/place |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/place
Content-Type: application/json

{
  "placeName": "강의실A"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
    "placeId": 1,
    "placeName": "강의실"
}

```

- Error Response

```jsx

```

- 스샷


- GetPlace

특정 조직의 장소목록을 반환합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/place |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/place
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "placeId": 1,
    "placeName": "강의실A"
}

```

- Error Response

```jsx

```

- 스샷


- ModifyDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/place/{placeId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/place/1
Content-Type: application/json

{
  "placeName": "강의실A"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "placeId": 1,
    "placeName": "강의실A"
}
```

- Error Response - 400

```jsx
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

- 스샷


- DeleteDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/place/{placeId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/place/1
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx

```


- device(디바이스) - api
- CreateDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/device |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/device
Content-Type: application/json

{
  "deviceSn": "air1",
  "deviceName": "에어컨1"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
    "deviceName": "에어컨1",
    "deviceSn": "air1"
  }

```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
  GET http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "deviceName": "에어컨1",
    "deviceSn": "air1"
}

```

- Error Response - 400

```jsx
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

- 스샷


- ModifyDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json

{
  "deviceName": "에어컨"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "deviceName": "에어컨",
    "deviceSn": "air1"
  }

```

- Error Response - 400

```jsx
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

- 스샷


- DeleteDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- 스샷


- GetDeviceByOrganizationId

특정 조직의 장치 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/device |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/device
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "deviceName": "에어컨",
    "deviceSn": "air1"
  }
]
```

- Error Response

```jsx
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

- 스샷



- sensor(센서) - api (수정)
- CreateSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor
Content-Type: application/json

{
  "sensorSn": "",
  "sensorName": "",
  "placeId": ""
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
}
```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "place": {
    "placeName": "class_b",
    "placeId": 2
  }
}

```

- Error Response - 400

```jsx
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

- 스샷


- ModifySensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json

{
  "sensorName": "",
  "placeId": 
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
}

```

- Error Response - 400

```jsx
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

- 스샷


- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- GetSensorByOrganizationId

특정 조직의 센서 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "sensorSn": "hum01",
    "sensorName": "습도1",
    "place": {
      "placeName": "class_a",
      "placeId": 1
    }
  },
  {
    "sensorSn": "hum02",
    "sensorName": "습도2",
    "place": {
      "placeName": "class_b",
      "placeId": 2
    }
  }
]
```

- Error Response

```jsx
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

- 스샷



- sensorType(센서 타입) - api
- CreateSensorType


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/sensor/sensorType |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/sensorType
Content-Type: application/json

{
  "sensorType": "magnetic"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "sensorTypeId": 7,
  "sensorType": "magnetic1"
}
```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetSensorType

센서 타입 목록 조회

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/sensorType |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/sensorType
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "sensorTypeId": 1,
    "sensorType": "temperature"
  },
  {
    "sensorTypeId": 2,
    "sensorType": "humidity"
  },
  {
    "sensorTypeId": 3,
    "sensorType": "co2"
  },
  {
    "sensorTypeId": 4,
    "sensorType": "magnetic"
  }
]
```

- Error Response

```jsx

```

- 스샷


- ModifySensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/sensorType/{sensorTypeId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/sensorType/7
Content-Type: application/json

{
  "sensorType": "magnetic1"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorTypeId": 7,
  "sensorType": "magnetic1"
}
```

- Error Response - 400

```jsx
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

- 스샷


- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/sensorType/{sensorTypeId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/sensorType/7
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- 스샷



- sensorTypeMappng(센서 타입 매핑) - api (uri수정)
- CreateSensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensorTypeMapping?sensorSn=hum02&sensorTypeId=2
Content-Type: application/json
```

- Response body - 201

```jsx
HTTP/1.1 201 
Content-Type: application/json

{
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}

```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}

_____________________________________________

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

- 스샷


- GetSensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}

```

- Error Response - 400

```jsx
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

- 스샷


- ModifySensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 2,
  "sensorSn": "hum02",
  "sensorTypeId": 2
}
```

- Error Response - 400

```jsx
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

- 스샷


- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 404

```jsx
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

- 스샷


- GetSensorTypeMappingList


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "recordId": ,
    "sensorType": {
      "sensorType": "humidity",
      "sensorTypeId": 2
    },
    "sensor": {
      "sensorSn": "24e124785c421885",
      "place": {
        "placeName": "class_a",
        "placeId": 6
      },
      "sensorName": null
    }
  }
]
```

- Error Response

```jsx

```


- generalConfig(일반 설정) - api (uri수정)
- CreateGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request - deviceSn 은 nullable 입니다.

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""

{
  "functionId": 2,
  "deviceSn": "air1"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01.301009"
  "deviceSn": "air1"
}
```

- Error Response - 400, 401

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
________________________________________________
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01"
  "deviceSn": "air1"
}
```

- Error Response - 400, 401

```jsx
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

- 스샷


- ModifyGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request - deviceSn 은 nullable 입니다.

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""

{
  "functionId": 2,
  "deviceSn": "air1"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "functionId": 2,
  "lastUpdateDate": "2024-05-08T13:12:18.938911"
  "deviceSn": "air1"
}

```

- Error Response - 400, 401

```jsx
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- DeleteGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 401

```jsx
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetGeneralConfigrByOrganizationId

특정 조직의 일반 설정 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/general |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/general
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "sensorSn": "",
    "sensorType": "",
    "functionName": "",
    "deviceSn": ""
  },
  {
    "sensorSn": "",
    "sensorType": "",
    "functionName": "",
    "deviceSn": ""
  }
]
```

- Error Response - 401

```jsx
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷



- valueConfig(사용자 설정) - api (uri수정, response 수정)
- CreateValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""

{
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Error Response - 400, 401

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Error Response - 400, 401

```jsx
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- ModifyValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""

{
  "firstEntry": "18",
  "secondEntry": "4"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "4"
}
```

- Error Response - 400, 401

```jsx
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- DeleteValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 401

```jsx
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

____________________________
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷


- GetValueConfigByOrganizationId

특정 조직의 사용자 설정 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/value |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/value
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "valueConfigNumber": 8,
    "sensorSn": "hum03",
    "sensorType": "humidity",
    "firstEntry": "18",
    "secondEntry": "4"
  }
]
```

- Error Response - 401

```jsx
HTTP/1.1 401

{
  "header": {
    "resultCode": 103,
    "resultMessage": "허가되지 않은 접근입니다."
  },
  "body": {
    "message": null
  }
}
```

- 스샷



- settingFunctionType(설정 기능 타입) - api
- GetSettingFunctionType

설정 기능 타입의 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/settingFunction |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/settingFunction
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "functionId": 1,
    "functionName": "read_only"
  },
  {
    "functionId": 2,
    "functionName": "custom"
  },
  {
    "functionId": 3,
    "functionName": "ai"
  }
]
```

- Error Response

```jsx

```

- 스샷



- redis 갱신 요청(FeignClient(value = “sensor-service”)) - api

rule엔진의 센서 데이터 수집 중에

redis에 존재하지 않는 키의 값이 들어오면 레디스에 추가 요청을 합니다.

- reloadRedis


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /org/{organizationName}/config |  |
- Request

```jsx
GET http://localhost:8080/org/nhnacademy1/config
Accept: application/json
```

- Response body - 201

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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


- Errorlog(에러로그) - api
- CreateErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/error/log |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/error/log
Accept: application/json

{
  "sensorSn": "",
  "sensorType": "",
  "value": ,
  "errorMsg": "",
}
```

- Response body - 201

```jsx
HTTP/1.1 200

{
  "logId": ,
  "timestamp": "".
  "value": ,
  "errorMsg": "",
  "sensor": {
  }
  "sensorType": {
  }
}
```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
```

- DeleteErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | DELETE | /api/sensor/error/log/{logId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/error/log/1
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- GetErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/error/log/org/{organizationId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/error/log/org/1
X-USER-ID: owner
```

- Response body - 201

```jsx
HTTP/1.1 200

[
  {
    "logId": ,
    "timestamp": "".
    "value": ,
    "errorMsg": "",
    "sensor": {
    }
    "sensorType": {
    }
  }
]
```

- Error Response

```jsx

```



- Devicelog(제어로그) - api
- CreateDevicelog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/device/log |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/error/log
Accept: application/json

{
  "deviceSn": "",
  "value": ,
}
```

- Response body - 201

```jsx
HTTP/1.1 200

{
  "logId": ,
  "timestamp": "".
  "value": ,
  "device": {
  }
}
```

- Error Response - 400

```jsx
HTTP/1.1 400 

{
  "header": {
    "resultCode": 101,
    "resultMessage": "이미 존재합니다."
  },
  "body": {
    "message": null
  }
}
```

- GetDevicelog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/device/log/org/{organizationId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/device/log/org/1
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "logId": ,
    "timestamp": "".
    "value": ,
    "device": {
    }
  }
]
```

- Error Response

```jsx

```



- redis 갱신 요청(FeignClient(value = “sensor-service”)) - api

rule엔진의 센서 데이터 수집 중에

redis에 존재하지 않는 키의 값이 들어오면 레디스에 추가 요청을 합니다.

- reloadRedis


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /org/{organizationId}/config |  |
- Request

```jsx
GET http://localhost:8080/org/nhnacademy1/config
Accept: application/json
```

- Response body - 201

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- 스샷




- config 조회 요청 - api

특정 센서의 설정을 조회합니다.

- getConfigs


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/config |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensor/24e124126c457594/sensorType/1/config
Accept: application/json
```

- Response body - 201

```jsx
HTTP/1.1 200

{
  "functionId": ,
  "functionName": ,
  "deviceSn": "",
  "value": [
      {
        "valueConfigNumber": ,
        "firstEntry": "",			
        "secondEntry": ""
      }
  ]
}
```

- Error Response - 400

```jsx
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

- 스샷