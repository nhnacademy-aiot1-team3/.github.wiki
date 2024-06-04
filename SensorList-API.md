# SensorList API

| 구분 | API 명 | 설명 |
|------|------|------|
| 센서목록 조회 | [센서목록 조회](#센서목록-조회) | 센서 목록을 조회합니다. |
| 장치 생성 | [장치 생성](#장치-생성) | 새 장치를 생성합니다. |
| 장치 조회 | [장치 조회](#장치-조회) | 장치를 조회합니다. |
| 장치 수정 | [센서 수정](#센서-수정) | 장치의 정보를 수정합니다. |
| 장치 삭제 | [센서 삭제](#센서-삭제) | 장치를 삭제합니다.  |
| 장소 조회 | [장소 조회](#장소-조회) | 장소를 조회합니다. |
| 장소 생성 | [장소 생성](#장소-생성) | 장소를 생성합니다. |
| 장소 수정 | [장소 수정](#장소-수정) | 장소를 수정합니다. |
| 장소 삭제 | [장소 삭제](#장소-삭제) | 장소를 삭제합니다. |
| 조직의 장치목록 조회 | [조직의 장치목록 조회](#조직의-장치목록-조회) | 조직의 장치목록을 조회합니다. |

<details>
<summary><h2>센서목록 조회</h2></summary>

센서 리스트를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/sensorList?sensorTypeId=2 \
     -H "Content-Type: application/json" \
     -H "X-USER-ID: owner"
```

| 메서드 | 요청 URL |
|----|-----|
| GET | /api/sensor/sensorList | sensorTypeId=(Integer) |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여수 | 설명 |
|---|---|---|---|
| Content-Type | String | 필수 | application/json |
| X-USER-ID | String | 필수 | {userId} |

### Response
\
&nbsp;
**Response Syntax**

```json

[
  {
    "organizationId": 1,
    "organizationName": "nhnacademy1",
    "place": [
      {
        "placeId": 1,
        "placeName": "class_a",
        "sensors": [
          {
            "sensorSn": "hum03",
            "sensorName": "습도3"
          }
        ]
      },
      {
        "placeId": 2,
        "placeName": "class_b",
        "sensors": [
          {
            "sensorSn": "hum02",
            "sensorName": "습도2"
          }
        ]
      }
    ]
  }
]
```
</details>

<details>
<summary><h2>장소 생성</h2></summary>

장소를 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/{organizationId}/place \
     -H "Content-Type: application/json
     -d '{
            "placeName": "강의실A"
         }'
```

| 메서드 | 요청 URL |
|---|---|
| POST | http://{SERVER_URL}/api/sensor/org/{organizationId}/place |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
|---|---|---|---|
| Content-Type | String | 필수 | application/json |

### Response
\
&nbsp;
**Response Syntax**

```json
{
    "placeId": 1,
    "placeName": "강의실"
}
```

</details>

<details>
<summary><h2>장소 조회</h2></summary>

장소를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/place \
     -H "Content-Type: application/json 
```
| 메서드 | 요청 URL |
|---|---|
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/place |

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
    "placeId": 1,
    "placeName": "강의실A"
}
```

</details>

<details>
<summary><h2>장소 수정</h2></summary>

장소를 수정합니다.

### Request
\
&nbsp;

```bash
curl -X PUT http://{SERVER_URL}/api/sensor/org/{organizationId}/place/{placeId} \
     -H "Content-Type: application/json \
     -d '{
           "placeName": "강의실A"
         }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/sensor/org/{organizationId}/place/{placeId} |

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
    "placeId": 1,
    "placeName": "강의실A"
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
<summary><h2>장소 삭제</h2></summary>

장소를 삭제합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/sensor/org/{organizationId}/place/{placeId} \
     -H "Content-Type: application/json" \
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/sensor/org/{organizationId}/place/{placeId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |

</details>

<details>
<summary><h2>장치 생성</h2></summary>

디바이스를 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/{organizationId}/device \
  -H "Content-Type: application/json" \
  -d '{ 
      	"deviceSn": "air1",
        "deviceName": "에어컨1"
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/sensor/org/{organizationId}/device |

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
    "deviceName": "에어컨1",
    "deviceSn": "air1"
  }

```

\
&nbsp;
**Error Response Syntax**
Error Response - 400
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
<summary><h2>장치 조회</h2></summary>

디바이스를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} \
  -H "Content-Type: application/json" 
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} |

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
    "deviceName": "에어컨1",
    "deviceSn": "air1"
}
```

\
&nbsp;
**Error Response Syntax**
Error Response - 400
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
</detaials>

<details>
<summary> <h2>장치 수정</h2> </summary>

디바이스를 수정합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X PUT http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} \
  -H "Content-Type: application/json" \
  -d '{ 
         "deviceName": "에어컨"
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} |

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
    "deviceName": "에어컨",
    "deviceSn": "air1"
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
<summary><h2>장치 삭제</h2></summary>

디바이스를 삭제합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} \
  -H "Content-Type: application/json" 
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/sensor/org/{organizationId}/device/{deviceSn} |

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
<summary><h2>조직의 장치목록 조회</h2></summary>

특정 조직의 장치 목록을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/device \
  -H "Content-Type: application/json" 
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/device |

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
    "deviceName": "에어컨",
    "deviceSn": "air1"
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
    "resultMessage": "존재하지 않습니다."
  },
  "body": {
    "message": null
  }
}
```

</details>