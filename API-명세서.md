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
  -d '{ \
      	"dates": ["2024-05-03 00:00:00","2024-05-03 01:00:00","2024-05-03 02:00:00","2024-05-03 03:00:00", "2024-05-03 04:00:00"], \
        "values": [23.0, 24.1, 24.57, 24.5, 25.2] \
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
  -d '{ \
      	"dates": ["2024-05-03 00:00:00","2024-05-03 01:00:00","2024-05-03 02:00:00","2024-05-03 03:00:00", "2024-05-03 04:00:00"], \
        "values": [71.0, 72.1, 68.8, 58.07, 65.07] \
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