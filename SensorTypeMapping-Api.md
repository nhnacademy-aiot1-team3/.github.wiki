# SensorTypeMapping API

센서와 센서타입의 매핑에 관한 테이블의 관리에 대한 api입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 매핑 조회 | [GetSensorTypeMapping](#getSensorTypeMapping) | 사용자를 로그인시킵니다. |
| 매핑 생성 | [Token 재발급](#token-재발급) | 기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다. |
| 매핑 수정 | [Login](#login) | 사용자를 로그인시킵니다. |
| 매핑 삭제 | [Token 재발급](#token-재발급) | 기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다. |
| 매핑 리스트 조회 | [Login](#login) | 사용자를 로그인시킵니다. |

<details>
<summary> <h2>GetSensorTypeMapping</h2> </summary>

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


