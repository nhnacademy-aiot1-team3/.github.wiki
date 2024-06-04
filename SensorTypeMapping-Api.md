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
curl -X GET http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping \
  -H "Content-Type: application/json" \
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |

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
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long |  | id |
| sensorSn | String |  | 센서의 시리얼넘버 |
| sensorTypeId | Integer |  | 센서의 타입 id |

</details>

<details>
<summary> <h2>CreateSensorTypeMapping</h2> </summary>
  
센서 타입 매핑을 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping \
  -H "Content-Type: application/json"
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
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long |  | id |
| sensorSn | String |  | 센서의 시리얼넘버 |
| sensorTypeId | Integer |  | 센서의 타입 id |

</details>
<details>
<summary> <h2>ModifySensorTypeMapping</h2> </summary>
  
센서 타입 매핑을 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X PUT http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |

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
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long |  | id |
| sensorSn | String |  | 센서의 시리얼넘버 |
| sensorTypeId | Integer |  | 센서의 타입 id |

</details>
<details>
<summary> <h2>DeleteSensorTypeMapping</h2> </summary>
  
센서 타입 매핑을 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X DELETE http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |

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
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| recordNumber | Long |  | id |
| sensorSn | String |  | 센서의 시리얼넘버 |
| sensorTypeId | Integer |  | 센서의 타입 id |

</details>