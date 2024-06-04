# Organization API

- 조직 관리 기능을 가진 API입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [모든 조직 조회](#모든-조직-조회) | 모든 조직 조회합니다. |
| 정보 조회 | [원하는 조직 한개 조회](#원하는-조직-한개-조회) | 원하는 조직 한개 조회합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 수정 | [기존 조직 이름만 수정](#기존-조직-이름만-수정) | 기존 조직 이름만 수정합니다. |
| 정보 삭제 | [기존 조직 삭제](#기존-조직-삭제) | 기존 조직 삭제합니다. |
| 정보 수정 | [serialNumber 수정](#serialNumber-수정) | serialNumber 수정합니다. |
| 정보 삭제 | [Gateway 삭제](#Gateway-삭제) | Gateway 삭제합니다. |
| 정보 삭제 | [controller 삭제](#controller-삭제) | controller 삭제합니다. |

<details>
<summary><h2>모든 조직 조회</h2></summary>
모든 조직 조회합니다.

### Request

\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations \
 -H "Content-Type": "application/json"
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response

```json
[
  {
    "organizationId": 1,
    "organizationName": "nhn 김해",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 2,
    "organizationName": "nhn김해",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 3,
    "organizationName": "nhn 제주",
    "gatewaySn": "dsdddd",
    "controllerSn": "aksfk"
  },
  {
    "organizationId": 10,
    "organizationName": "nhn 대전",
    "gatewaySn": null,
    "controllerSn": null
  }
]
```
</details>

<details>
<summary><h2>원하는 조직 한개 조회</h2></summary>
원하는 조직 한개 조회합니다.

### Request

\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/organizations/{organizationId} \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/organizations/{organizationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response
\
&nbsp;
**성공 시**
```json
{
  "organizationId": 18,
  "organizationName": "nhn num1",
  "gatewaySn": null,
  "controllerSn": null
}
```
\
&nbsp;
**조회한 조직이 없을 경우**
```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-02T09:44:45.940910067"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>

<details>
<summary><h2>새로운 조직 생성</h2></summary>
새로운 조직 생성합니다.


### Request

```bash
curl -X POST http://{SERVER_URL}/api/account/organizations
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json" \
 -d '{
       "organizationName": "조직 이름",
       "gatewaySn": "******",
       "controllerSn": "*******"
     }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/account/organizations |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response
\
&nbsp;
**성공 시**
```json
{
  "message": "success"
}
```
\
&nbsp;
**이름이 같을 경우**
```json
{
  "headers": {
    "resultCode": 400,
    "resultMessage": "이미 존재하는 조직입니다",
    "localDateTime": "2024-05-01T17:48:13.764296321"
  },
  "body": {
    "message": "이미 존재하는 조직입니다"
  }
}
```
</details>

<details>
<summary><h2>기존 조직 이름만 수정</h2></summary>
기존 조직 이름만 수정합니다.

이름, gateway SerialNumber, controller SerialNumber를 수정함
→ gateway SerialNumber, controller SerialNumber를 null로 넣을 경우 기존 값 보존

### Request

```bash
curl -X PUT http://{SERVER_URL}/organizations/{organizationId} \
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
 -d '{ 
       "organizationName": "*******"
     }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/account/organizations/{organizationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response

\
&nbsp;
**성공 시**

```bash
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 01:20:28 GMT
```

\
&nbsp;
**조직이 존재하지 않을 시**

```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T10:21:07.791874118"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
\
&nbsp;
**이미 사용중인 이름으로 바꾸려 할때**

```json
{
  "header": {
    "resultCode": 400,
    "resultMessage": "이미 존재하는 조직입니다",
    "localDateTime": "2024-05-10T11:09:11.100654"
  },
  "body": {
    "message": "이미 존재하는 조직입니다"
  }
}
```
</details>

<details>
<summary><h2>기존 조직 삭제</h2></summary>
기존 조직 삭제합니다.

### Request

```bash
curl -X DELETE localhost:8090/api/account/organizations/{organizationId} \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/account/organizations/{organizationId} |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response body

\
&nbsp;
**성공 시**
```json
{
  "message": "success"
}
```
\
&nbsp;
**조회한 조직이 없을 때**

```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-02T00:26:16.825421034"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>

<details>
<summary><h2>serialNumber 수정</h2></summary>
serialNumber 수정합니다. (gatewaySn 혹은 controllerSn)

### Request

```bash
curl -X PUT http://{SERVER_URL}/api/account/organizations/{organizationId}/gatewayAndController \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
 -d '{
       "gatewaySn": "gateway Serial Number",
       "controllerSn": "controller Serial Number"
     }'
```

| 메서드 | 요청 URL |
| --- | --- |
| PUT | http://{SERVER_URL}/api/account/organizations/{organizationId}/gatewayAndController |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response
\
&nbsp;
**성공 시**
```bash
HTTP/1.1 200 
Content-Type: application/json
Date: Fri, 03 May 2024 01:38:51 GMT
```
\
&nbsp;
**조회한 조직이 없을 시**

```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T10:39:13.389052987"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>

<details>
<summary><h2>Gateway 삭제</h2></summary>
Gateway 삭제합니다. (gatewaySn 삭제)

### Request

```jsx
curl -X DELETE http://{SERVER_URL}/api/account/organizations/{organizationId}/gateway
 -H "Content-Type": "application/json" \
 -H "Accept" : "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/account/organizations/{organizationId}/gateway |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response
\
&nbsp;
**성공 시**
```bash
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 04:54:41 GMT
```

\
&nbsp;
**조회한 조직이 없을 시**

```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T13:54:03.589751718"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>

<details>
<summary><h2>controller 삭제</h2></summary>
controller 삭제합니다. (controllerSn 삭제)

### Request

```bash
curl -X DELETE http://{SERVER_URL}/api/account/organizations/{organizationId}/controller \
 -H "Content-Type": "application/json" \
 -H "Accept": "application/json"
```

| 메서드 | 요청 URL |
| --- | --- |
| DELETE | http://{SERVER_URL}/api/account/organizations/{organizationId}/controller |

\
&nbsp;
**Request Header**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |
| Accept | String | 필수 | application/json |

### Response
\
&nbsp;
**성공 시**
```bash
HTTP/1.1 204 
Content-Type: application/json
Date: Fri, 03 May 2024 04:56:10 GMT
```

\
&nbsp;
**조회한 조직이 없을 시**

```json
{
  "headers": {
    "resultCode": 404,
    "resultMessage": "조회한 조직이 없습니다",
    "localDateTime": "2024-05-03T13:56:39.080637106"
  },
  "body": {
    "message": "조회한 조직이 없습니다"
  }
}
```
</details>