# Auth API

사용자 인증, JWT Token 검증 및 발급하는 기능을 제공합니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| token 생성 | token 재발급   | 기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다. |

## Token 재발급

기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/auth/token/reissue \
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/auth/token/reissue |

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

***

# Account API