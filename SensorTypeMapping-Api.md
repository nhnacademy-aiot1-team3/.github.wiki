# SensorTypeMapping API

센서와 센서타입의 매핑에 관한 테이블의 관리에 대한 api입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 매핑 조회 | [GetSensorTypeMapping](#getSensorTypeMapping) | 센서 타입 매핑을 조회합니다. |
| 매핑 생성 | [CreateSensorTypeMapping](#createSensorTypeMapping) | 센서 타입 매핑을 생성합니다. |
| 매핑 수정 | [ModifySensorTypeMapping](#modifySensorTypeMapping) | 센서 타입 매핑을 수정합니다. |
| 매핑 삭제 | [DeleteSensorTypeMapping](#deleteSensorTypeMapping) | 센서 타입 매핑을 삭제합니다. |
| 매핑 리스트 조회 | [GetSensorTypeMappingList](#getSensorTypeMappingList) | 센서 타입 매핑 리스트를 조회합니다. |

<details>
<summary> <h2>GetSensorTypeMapping</h2> </summary>

센서 타입 매핑을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping \
  -H "Content-Type: application/json" \
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |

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
    "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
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


