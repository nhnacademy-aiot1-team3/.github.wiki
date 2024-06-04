# Organization API

- 조직 관리 기능을 가진 API입니다.
\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [모든 조직 조회](#모든-조직-조회) | 모든 조직 조회합니다. |
| 정보 조회 | [원하는 조직 한개 조회](#원하는-조직-한개-조회) | 원하는 조직 한개 조회합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |
| 정보 생성 | [새로운 조직 생성](#새로운-조직-생성) | 새로운 조직 생성합니다. |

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
| GET | /api/account/organizations |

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
| GET | /api/account/organizations/{organizationId} |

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
| POST | /api/account/organizations |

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

| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 수정 | PUT | /api/account/organizations/{organizationId} |  |
- Request

```jsx
PUT localhost:8090/organizations/{organizationId}
Content-Type: application/json
Accept: application/json

{ 
  "organizationName": "*******"
}
```

- Response body - 200

```jsx
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 01:20:28 GMT
```

- Error Response - 404, 400

조직이 존재하지 X - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 01:21:07 GMT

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

이미 사용중인 이름으로 바꾸려 할때 - 400

```jsx
HTTP/1.1 400 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 10 May 2024 02:09:11 GMT
Connection: close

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


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId} |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/5
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 10 May 2024 04:24:16 GMT

{
  "message": "success"
}
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Wed, 01 May 2024 15:26:16 GMT

{
  "headers": {
    "resultCode": ***,
    "resultMessage": "*************",
    "localDateTime": "2024-05-02T00:26:16.825421034"
  },
  "body": {
    "message": "***************"
  }
}

HEADERS
실패 404
resultMessage : 조회한 조직이 없습니다

BODY
message : 조회한 조직이 없습니다

```
</details>

<details>
<summary><h2>serialNumber 수정 (gatewaySn 혹은 controllerSn)</h2></summary>
serialNumber 수정합니다. (gatewaySn 혹은 controllerSn)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | PUT | /api/account/organizations/{organizationId}/gatewayAndController |  |
- Request

```jsx
PUT localhost:8090/api/account/organizations/{organizationId}/gatewayAndController
Content-Type: application/json
Accept: application/json

{
  "gatewaySn": "gateway Serial Number",
  "controllerSn": "controller Serial Number"
}
```

- Response body - 200

```jsx
HTTP/1.1 200 
Content-Type: application/json
Date: Fri, 03 May 2024 01:38:51 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 01:39:13 GMT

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
<summary><h2>Gateway 삭제 (gatewaySn 삭제)</h2></summary>
Gateway 삭제합니다. (gatewaySn 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId}/gateway |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/22/gateway
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 200
Content-Type: application/json
Date: Fri, 03 May 2024 04:54:41 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 04:54:03 GMT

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
<summary><h2>controller 삭제 (controllerSn 삭제)</h2></summary>
controller 삭제합니다. (controllerSn 삭제)


| 기능 | method | path | queryString |
| --- | --- | --- | --- |
| 삭제 | DELETE | /api/account/organizations/{organizationId}/controller |  |
- Request

```jsx
DELETE localhost:8090/api/account/organizations/22/controller
Content-Type: application/json
Accept: application/json
```

- Response body - 200

```jsx
HTTP/1.1 204 
Content-Type: application/json
Date: Fri, 03 May 2024 04:56:10 GMT
```

- Error Response - 404

```jsx
HTTP/1.1 404 
Content-Type: application/json
Transfer-Encoding: chunked
Date: Fri, 03 May 2024 04:56:39 GMT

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