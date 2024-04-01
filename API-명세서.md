# Auth API

사용자 인증, JWT Token 검증 및 발급하는 기능을 제공합니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 생성 | [token 재발급](##Token-재발급) | 기존의 refresh token을 가지고 JWT token(access과 refresh) 재발급합니다. |

<details>
<summary> <h2> Token 재발급 </h2> </summary>
  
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

</details>



***

# Account API

사용자의 정보 생성, 조회, 수정, 삭제하는 기능을 제공합니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 생성 | [사용자 생성](##사용자-생성) | 사용자를 생성합니다. |
| 정보 조회 | [사용자 조회](##사용자-조회) | 특정한 사용자를 조회합니다. |

<details>
<summary><h2>사용자 생성</h2></summary>

사용자를 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/member \
  -H "Content-Type: application/json" \
  -d '{ \
      	"id": "shane", \
        "password": "shaneiscool" \
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/member |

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
<summary><h2>사용자 조회</h2></summary>

특정한 사용자를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/member/{memberId}
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/member/{memberId} |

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

