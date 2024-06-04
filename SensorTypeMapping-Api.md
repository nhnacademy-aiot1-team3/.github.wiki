- CreateSensorTypeMapping (센서 타입 매핑 생성)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensorTypeMapping?sensorSn=hum02&sensorTypeId=2
Content-Type: application/json
```

- Response  - 201

```jsx
HTTP/1.1 201 
Content-Type: application/json

{
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}
```

- Error Response - 400

```jsx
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

_____________________________________________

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

- GetSensorTypeMapping (센서 타입 매핑 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response  - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": ,
  "sensorSn": "",
  "sensorTypeId": 
}

```

- Error Response - 400

```jsx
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

- ModifySensorTypeMapping (센서 타입 매핑 수정)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response  - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 2,
  "sensorSn": "hum02",
  "sensorTypeId": 2
}
```

- Error Response - 400

```jsx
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

- DeleteSensorTypeMapping (센서 타입 매핑 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response  - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx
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

- GetSensorTypeMappingList (센서 타입 매핑 리스트 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/org/{organizationId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensorTypeMapping
Content-Type: application/json
```

- Response  - 200

```jsx
HTTP/1.1 200

[
  {
	  "recordId": ,
    "sensorType": {
      "sensorType": "humidity",
      "sensorTypeId": 2
    },
    "sensor": {
      "sensorSn": "24e124785c421885",
      "place": {
        "placeName": "class_a",
        "placeId": 6
      },
      "sensorName": null
    }
  }
]
```

- Error Response - x

```jsx

```


