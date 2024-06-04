- notification(공지사항)
- GetNotifications (모든 공지사항 들고오기)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/account/notifications/{notificationId} | ?id=123&pw=1234 |
- Request

```jsx
GET localhost:8090/api/account/notifications
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:37:24 GMT

[
  {
    "notificationId": 2,
    "title": "DDDDD",
    "author": "admin",
    "date": "2024-05-13T10:30:46"
  },
  {
    "notificationId": 3,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:34:39"
  },
  {
    "notificationId": 4,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:36:09"
  },
  {
    "notificationId": 5,
    "title": "ㅇㅇㅇㅇ",
    "author": "admin",
    "date": "2024-05-13T10:36:49"
  }
]

```

- Error Response → X

- GetNotification (특정 공지사항 들고오기)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/account/notifications/{notificationId} |  |
- Request

```jsx
GET localhost:8090/api/account/notifications/1
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:40:21 GMT

{
  "notificationId": 3,
  "title": "ㅇㅇㅇㅇ",
  "contents": null,
  "date": "2024-05-13T10:34:39",
  "memberId": "admin",
  "file": null
}
```

- Error Response -  404

없는 공지사항 - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:41:50 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:41:50.159962161"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```

- PostNotification (공지사항 추가)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/account/notifications |  |
- Request

```jsx
POST localhost:8090/api/account/notifications
Content-Type: application/json
Accept: application/json
X-USER-ID: admin

{
  "title": "ㅇㅇㅇㅇ",
  "content": "DDDDD",
  "file": null
}
```

- Response body - 200

```jsx
HTTP/1.1 201 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:34:38 GMT

{
  "message": "success"
}
```

- Error Response - 404

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:33:16 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-13T10:33:16.970889477"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```


- PutNotification (기존 공지사항 수정)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | PUT | /api/account/notifications/{notificationId} |  |
- Request

```jsx
PUT localhost:8090/api/account/notifications/2
Content-Type: application/json
Accept: application/json
X-USER-ID: admin

{
  "title": "",
  "content": "",
  "file": null
}
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:49:02 GMT

{
  "message": "success"
}
```

- Error Response - 404, 404

404 - 없는 공지사항

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:46:15 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:46:15.887903484"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```

404 - 없는 멤버

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:46:57 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 멤버가 없습니다.",
    "localDateTime": "2024-05-13T10:46:57.257047508"
  },
  "body": {
    "message": "조회한 멤버가 없습니다."
  }
}
```


- DeleteNotification(공지사항 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | DELETE | /api/account/notifications/{notificationId} |  |
- Request

```jsx
DELETE localhost:8090/api/account/notifications/1
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:53:58 GMT

{
  "message": "success"
}
```

- Error Response - 404

404 - 없는 공지사항

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Mon, 13 May 2024 01:53:10 GMT

{
  "header": {
    "resultCode": 404,
    "resultMessage": "조회한 공지사항을 찾을 수 없습니다",
    "localDateTime": "2024-05-13T10:53:10.930780119"
  },
  "body": {
    "message": "조회한 공지사항을 찾을 수 없습니다"
  }
}
```

---

- sensorList(센서리스트) - api (배포예정)
- GetSensorList


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | Get | /api/sensor/sensorList | sensorTypeId=(Integer) |
- Request

```jsx
GET http://localhost:8080/api/sensor/sensorList?sensorTypeId=2
Content-Type: application/json
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 201 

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

- Error Response

```jsx

```


- place(장소) - api (배포예정)
- CreatePlace


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/place |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/place
Content-Type: application/json

{
  "placeName": "강의실A"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
    "placeId": 1,
    "placeName": "강의실"
}

```

- Error Response

```jsx

```

- GetPlace

특정 조직의 장소목록을 반환합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/place |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/place
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "placeId": 1,
    "placeName": "강의실A"
}

```

- Error Response

```jsx

```


- ModifyDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/place/{placeId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/place/1
Content-Type: application/json

{
  "placeName": "강의실A"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "placeId": 1,
    "placeName": "강의실A"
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


- DeleteDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/place/{placeId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/place/1
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400

```jsx

```


- device(디바이스) - api
- CreateDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/device |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/device
Content-Type: application/json

{
  "deviceSn": "air1",
  "deviceName": "에어컨1"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
    "deviceName": "에어컨1",
    "deviceSn": "air1"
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
```

- GetDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
  GET http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "deviceName": "에어컨1",
    "deviceSn": "air1"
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

- ModifyDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json

{
  "deviceName": "에어컨"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
    "deviceName": "에어컨",
    "deviceSn": "air1"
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

- DeleteDevice


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/device/{deviceSn} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/device/air1
Content-Type: application/json
```

- Response body - 200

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

- GetDeviceByOrganizationId

특정 조직의 장치 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/device |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/device
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "deviceName": "에어컨",
    "deviceSn": "air1"
  }
]
```

- Error Response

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

- sensor(센서) - api (수정)
- CreateSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor
Content-Type: application/json

{
  "sensorSn": "",
  "sensorName": "",
  "placeId": ""
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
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
```

- GetSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "place": {
    "placeName": "class_b",
    "placeId": 2
  }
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

- ModifySensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json

{
  "sensorName": "",
  "placeId": 
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorSn": "hum02",
  "sensorName": "습도2",
  "placeId": 2,
  "placeName": "class_b"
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

- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum02
Content-Type: application/json
```

- Response body - 200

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

- GetSensorByOrganizationId

특정 조직의 센서 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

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

- Error Response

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

- sensorType(센서 타입) - api
- CreateSensorType


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/sensor/sensorType |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/sensorType
Content-Type: application/json

{
  "sensorType": "magnetic"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "sensorTypeId": 7,
  "sensorType": "magnetic1"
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
```

- GetSensorType

센서 타입 목록 조회

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/sensorType |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/sensorType
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "sensorTypeId": 1,
    "sensorType": "temperature"
  },
  {
    "sensorTypeId": 2,
    "sensorType": "humidity"
  },
  {
    "sensorTypeId": 3,
    "sensorType": "co2"
  },
  {
    "sensorTypeId": 4,
    "sensorType": "magnetic"
  }
]
```

- Error Response

```jsx

```

- ModifySensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/sensorType/{sensorTypeId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/sensorType/7
Content-Type: application/json

{
  "sensorType": "magnetic1"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "sensorTypeId": 7,
  "sensorType": "magnetic1"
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

- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/sensorType/{sensorTypeId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/sensorType/7
Content-Type: application/json
```

- Response body - 200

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

- sensorTypeMappng(센서 타입 매핑) - api (uri수정)
- CreateSensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensorTypeMapping?sensorSn=hum02&sensorTypeId=2
Content-Type: application/json
```

- Response body - 201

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

- GetSensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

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

- ModifySensorTypeMapping


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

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


- DeleteSensor


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorTypeId/{sensorTypeId}/sensorTypeMapping |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum02/sensorTypeId/2/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 404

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


- GetSensorTypeMappingList


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensorTypeMapping |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensorTypeMapping
Content-Type: application/json
```

- Response body - 200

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

- Error Response

```jsx

```


- generalConfig(일반 설정) - api (uri수정)
- CreateGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request - deviceSn 은 nullable 입니다.

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""

{
  "functionId": 2,
  "deviceSn": "air1"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01.301009"
  "deviceSn": "air1"
}
```

- Error Response - 400, 401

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

- GetGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "functionId": 1,
  "lastUpdateDate": "2024-05-08T11:25:01"
  "deviceSn": "air1"
}
```

- Error Response - 400, 401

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

- ModifyGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request - deviceSn 은 nullable 입니다.

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""

{
  "functionId": 2,
  "deviceSn": "air1"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "functionId": 2,
  "lastUpdateDate": "2024-05-08T13:12:18.938911"
  "deviceSn": "air1"
}

```

- Error Response - 400, 401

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

- DeleteGeneralConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/general |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/general
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 401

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


- GetGeneralConfigrByOrganizationId

특정 조직의 일반 설정 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/general |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/general
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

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

- Error Response - 401

```jsx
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

- valueConfig(사용자 설정) - api (uri수정, response 수정)
- CreateValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""

{
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Response body - 201

```jsx
HTTP/1.1 201 

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Error Response - 400, 401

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

- GetValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "3"
}
```

- Error Response - 400, 401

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

- ModifyValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
PUT http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""

{
  "firstEntry": "18",
  "secondEntry": "4"
}
```

- Response body - 200

```jsx
HTTP/1.1 200

{
  "recordNumber": 7,
  "valueConfigNumber": 8,
  "firstEntry": "18",
  "secondEntry": "4"
}
```

- Error Response - 400, 401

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

- DeleteValueConfig


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/value/{valueConfigId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/org/1/sensor/hum03/sensorType/2/value/1
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200
```

- Error Response - 400, 401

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

- GetValueConfigByOrganizationId

특정 조직의 사용자 설정 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/value |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/1/value
Content-Type: application/json
X-USER-ID: ""
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "valueConfigNumber": 8,
    "sensorSn": "hum03",
    "sensorType": "humidity",
    "firstEntry": "18",
    "secondEntry": "4"
  }
]
```

- Error Response - 401

```jsx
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

- settingFunctionType(설정 기능 타입) - api
- GetSettingFunctionType

설정 기능 타입의 목록을 조회합니다.

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/settingFunction |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/settingFunction
Content-Type: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "functionId": 1,
    "functionName": "read_only"
  },
  {
    "functionId": 2,
    "functionName": "custom"
  },
  {
    "functionId": 3,
    "functionName": "ai"
  }
]
```

- Error Response

```jsx

```

- redis 갱신 요청(FeignClient(value = “sensor-service”)) - api

rule엔진의 센서 데이터 수집 중에

redis에 존재하지 않는 키의 값이 들어오면 레디스에 추가 요청을 합니다.

- reloadRedis


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /org/{organizationName}/config |  |
- Request

```jsx
GET http://localhost:8080/org/nhnacademy1/config
Accept: application/json
```

- Response body - 201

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


- Errorlog(에러로그) - api
- CreateErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/error/log |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/error/log
Accept: application/json

{
  "sensorSn": "",
  "sensorType": "",
  "value": ,
  "errorMsg": "",
}
```

- Response body - 201

```jsx
HTTP/1.1 200

{
  "logId": ,
  "timestamp": "".
  "value": ,
  "errorMsg": "",
  "sensor": {
  }
  "sensorType": {
  }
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
```

- DeleteErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | DELETE | /api/sensor/error/log/{logId} |  |
- Request

```jsx
DELETE http://localhost:8080/api/sensor/error/log/1
```

- Response body - 200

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

- GetErrorLog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/error/log/org/{organizationId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/error/log/org/1
X-USER-ID: owner
```

- Response body - 201

```jsx
HTTP/1.1 200

[
  {
    "logId": ,
    "timestamp": "".
    "value": ,
    "errorMsg": "",
    "sensor": {
    }
    "sensorType": {
    }
  }
]
```

- Error Response

```jsx

```



- Devicelog(제어로그) - api
- CreateDevicelog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/sensor/device/log |  |
- Request

```jsx
POST http://localhost:8080/api/sensor/error/log
Accept: application/json

{
  "deviceSn": "",
  "value": ,
}
```

- Response body - 201

```jsx
HTTP/1.1 200

{
  "logId": ,
  "timestamp": "".
  "value": ,
  "device": {
  }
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
```

- GetDevicelog


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/device/log/org/{organizationId} |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/device/log/org/1
X-USER-ID: owner
```

- Response body - 200

```jsx
HTTP/1.1 200

[
  {
    "logId": ,
    "timestamp": "".
    "value": ,
    "device": {
    }
  }
]
```

- Error Response

```jsx

```



- redis 갱신 요청(FeignClient(value = “sensor-service”)) - api

rule엔진의 센서 데이터 수집 중에

redis에 존재하지 않는 키의 값이 들어오면 레디스에 추가 요청을 합니다.

- reloadRedis


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /org/{organizationId}/config |  |
- Request

```jsx
GET http://localhost:8080/org/nhnacademy1/config
Accept: application/json
```

- Response body - 201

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

- config 조회 요청 - api

특정 센서의 설정을 조회합니다.

- getConfigs


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/config |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensor/24e124126c457594/sensorType/1/config
Accept: application/json
```

- Response body - 201

```jsx
HTTP/1.1 200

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