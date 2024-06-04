- batteryLevel(배터리 레벨) - api
- getBatteryLevels (sensor들의 battery level 조회)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 조회 | GET | /api/sensor/battery-levels/fields/{fieldType}/branches/{branchName}/endpoint/battery_level |  |
- Request

```jsx
GET /api/sensor/battery-levels/fields/value/branches/nhnacademy/endpoint/battery_level
Content-Type: application/json;charset=UTF-8
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
   {
     "time": "2024-06-04T14:10:19..564862214z",
     "place": "office",
     "device": "24e124141d181415",
     "branch": "nhnacademy",
     "topic": "data/s/databo3/b/nhnacademy/p/office/d/24e124141d181415/e/battery_level",
     "value": 68
    }
  ]
}
```

- Error Response → X