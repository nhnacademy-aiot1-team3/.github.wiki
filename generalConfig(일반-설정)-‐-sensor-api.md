# Sensor API

generalConfig에 관한 기능 제공
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 일반 설정 생성 | [CreateGeneralConfig](#CreateGeneralConfig) | 일반 설정을 생성합니다. |
| 일반 설정 수정 | [GetGeneralConfig](#GetGeneralConfig) | 일반 설정을 조회합니다. |
| 일반 설정 수정 | [ModifyGeneralConfig](#ModifyGeneralConfig) | 일반 설정을 수정합니다. |
| 일반 설정 수정 | [DeleteGeneralConfig](#DeleteGeneralConfig) | 일반 설정을 삭제합니다. |
| 일반 설정 수정 | [GetGeneralConfigrByOrganizationId](#GetGeneralConfigrByOrganizationId) | 특정 조직의 일반 설정 목록을 조회합니다. |

<details>
<summary> <h2>CreateGeneralConfig</h2> </summary>

일반 설정을 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/1/sensor/hum03/sensorType/2/general \
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
  -d '{
        "functionId": 2,
        "deviceSn": "air1"
       }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Authorization | String | 필수 | 인증 키 |
| functionId | String | 필수 | 기능 번호(READ_ONLY/CUSTOM/AI) |
| deviceSn | String | 필수 X | 디바이스 센서 |

### Response

\
&nbsp;
**Response Syntax**

```json
{
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01.301009"
  "deviceSn": "air1"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long | 필수 | generalConfig 순서 |
| functionId | Long | 필수 | 기능 번호 |
| lastUpdateDate | LocalDateTime | 필수 X | 마지막 업데이트 날짜 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |

### Error

\
&nbsp;
**Error Syntax**

```json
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

</details>

<details>
<summary> <h2>GetGeneralConfig</h2> </summary>

generalConfig를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general \
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |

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
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01"
  "deviceSn": "air1"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long | 필수 | generalConfig 순서 |
| functionId | Long | 필수 | 기능 번호 |
| lastUpdateDate | LocalDateTime | 필수 X | 마지막 업데이트 날짜 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |

</details>

### Error

\
&nbsp;
**Error Syntax**

```json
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

</details>

<details>
<summary> <h2>ModifyGeneralConfig</h2> </summary>

generalConfig를 수정합니다.

### Request
\
&nbsp;
**Request Syntax**
deviceSn 은 nullable 입니다.

```bash
curl -X PUT http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general\
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
  -d '{
        "functionId": 2,
        "deviceSn": "air1"
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Authorization | String | 필수 | 인증 키 |
| Content-Type | String | 필수 | application/json |
| functionId | String | 필수 | 기능 번호(READ_ONLY/CUSTOM/AI) |
| deviceSn | String | 필수 X | 디바이스 센서 |

### Response

\
&nbsp;
**Response Syntax**

```json
{
  "recordNumber": 7,
  "functionId": 2,
  "lastUpdateDate": "2024-05-08T13:12:18.938911"
  "deviceSn": "air1"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long | 필수 | generalConfig 순서 |
| functionId | Long | 필수 | 기능 번호 |
| lastUpdateDate | LocalDateTime | 필수 X | 마지막 업데이트 날짜 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |

</details>

### Error

\
&nbsp;
**Error Syntax**

```json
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


</details>

<details>
<summary> <h2>DeleteGeneralConfig</h2> </summary>

generalConfig를 삭제합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general\
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL} /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general|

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
HTTP/1.1 200
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |

</details>

### Error

\
&nbsp;
**Error Syntax**

```json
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

<details>
<summary> <h2>GetGeneralConfigrByOrganizationId</h2> </summary>

특정 조직의 일반 설정 목록을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/general \
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/general |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Authorization | String | 필수 | 인증 키 |

### Response

\
&nbsp;
**Response Syntax**

```json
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

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| sensorSn | Long | 필수 |sensor 시리얼 넘버 |
| sensorType | Long | 필수 | sensor 종류 |
| functionName | LocalDateTime | 필수 X | 기능 번호 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |

### Error

\
&nbsp;
**Error Syntax**

```json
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
