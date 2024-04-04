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
  -d '{ \
      	"id": "shane", \
        "password": "shaneiscool" \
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

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |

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
  -d '{ \
      	"id": "shane", \
        "password": "shaneiscool" \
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
