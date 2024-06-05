### Sensor API

* [SensorList API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/SensorList-API)
* [SensorTypeMapping API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/SensorTypeMapping-Api)
* [Config API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/CONFIG-API)
* [GeneralConfig API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/GeneralConfig-API)
* [BatteryLevel API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/BatteryLevel-API)

| 구분 | API 명 | 설명 |
|-----|-----|-----|
| 센서 생성 | [센서 생성](#센서-생성) | |
| 센서 조회 | [센서 조회](#센서-조회) | |
| 센서 수정 | [센서 수정](#센서-수정) | |
| 센서 삭제 | [센서 삭제](#센서-삭제) | |
| 조직의 센서목록 조회 | [조직의 센서목록 조회](#조직의-센서목록-조회) | |

<details>
<summary><h2>센서 생성</h2></summary>

센서를 생성합니다.


### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor \
  -H "Content-Type: application/json" \
  -d '{ 
      	"sensorSn": "",
        "sensorName": "",
        "placeId": ""
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor |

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
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
}
```

\
&nbsp;
**Error Response Syntax**

```json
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
</details>

<details>
<summary><h2>센서 조회</h2></summary>

센서를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} |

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
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "place": {
    "placeName": "class_b",
    "placeId": 2
  }
}
```

\
&nbsp;
**Error Response Syntax**

```json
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
<summary><h2>센서 수정</h2></summary>

센서를 수정합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X PUT http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} \
     -H "Content-Type: application/json"
     -d '{
             "sensorName": "",
             "placeId": 
         }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} |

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
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
}
```

\
&nbsp;
**Error Response Syntax**

```json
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
<summary><h2>센서 삭제</h2></summary>

센서를 삭제합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} \
     -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn} |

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

```

\
&nbsp;
**Error Response Syntax**

```json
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
<summary><h2>조직의 센서목록 조회</h2></summary>

특정 조직의 센서 목록을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor \
     -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor |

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

\
&nbsp;
**Error Response Syntax**

```json
{
  "header": {
    "resultCode": 102,
    "resultMessage": "존재하지 않습니."
  },
  "body": {
    "message": null
  }
}
```
</details>

