# BatteryLevel API

BatteryLevel에 관한 기능 제공
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 일반 설정 생성 | [getBatteryLevels](#getBatteryLevels) | sensor들의 battery Level을 조회합니다. |

<details>
<summary> <h2>getBatteryLevels</h2> </summary>

sensor들의 battery Level을 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}
/api/sensor/battery-levels/fields/{fieldType}/branches/{branchName}/endpoint/battery_level\
  -H "Authorization: Bearer {API_KEY}" \
  -H "Content-Type: application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/sensor/battery-levels/fields/{fieldType}/branches/{branchName}/endpoint/battery_level |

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

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| data | Object | 필수 | time, place, device, brach, topic, value의 값을 알려주는 object List |

</details>