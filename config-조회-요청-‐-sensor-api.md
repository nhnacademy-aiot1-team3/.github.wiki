- getConfigs (특정 센서의 설정을 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/org/{organizationId}/sensor/{sensorSn}/sensorType/{sensorTypeId}/config |  |
- Request

```jsx
GET http://localhost:8080/api/sensor/org/29/sensor/24e124126c457594/sensorType/1/config
Accept: application/json
```

- Response body - 200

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

- postOrganization (새로운 조직 생성)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 생성 | POST | /api/account/organizations |  |
- Request

```jsx
POST localhost:8090/api/account/organizations
Content-Type: application/json
Accept: application/json

{
  "organizationName": "조직 이름",
  "gatewaySn": "******",
  "controllerSn": "*******"
}
```
