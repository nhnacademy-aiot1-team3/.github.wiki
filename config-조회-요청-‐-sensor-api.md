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
| functionId | Long | 필수 | 기능 번호 |
| functionName | String | 필수 | 기능 이름 |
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

```

</details>
