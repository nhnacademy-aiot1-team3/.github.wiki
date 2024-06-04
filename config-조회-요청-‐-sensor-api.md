# Sensor API

Config에 관한 기능 제공
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 특정 센서의 설정 조회 | [GetConfigs](#GetConfigs) | 특정 센서의 설정을 조회합니다. |

<details>
<summary> <h2>GetConfigs</h2> </summary>

특정 센서의 설정을 조회합니다.
### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/config \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/config |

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

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| functionId | Long | 필수 | generalConfig 순서 |
| functionName | Long | 필수 | 기능 번호 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |
| value | Object | 필수 | 마지막 업데이트 날짜 |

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
| lastUpdateDate | LocalDateTime | 필수 | 마지막 업데이트 날짜 |
| deviceSn | String | 필수 | 디바이스 시리얼 넘버 |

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