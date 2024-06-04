# Account API

- 사용자의 정보 생성, 조회, 수정, 삭제하는 기능을 제공합니다.
- [Member API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/Member-API)
- [Organization API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/Organization-API)
- [MemberOrgs API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/MemberOrgs-API)
- [Notification API](https://github.com/nhnacademy-aiot1-team3/.github/wiki/Notification-API)

\
&nbsp;

| 구분   | API 명 | 설명 |
|--------|--------|------|
| 정보 조회 | [사용자 조회](#사용자-조회) | 특정한 사용자를 조회합니다. |
| 정보 생성 | [사용자 생성](#사용자-생성) | 사용자를 생성합니다. |


<details>
<summary><h2>사용자 조회</h2></summary>

특정한 사용자를 조회합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X GET http://{SERVER_URL}/api/account/member/{memberId}
```

| 메서드 | 요청 URL |
| --- | --- |
| GET | http://{SERVER_URL}/api/account/member/{memberId} |

### Response

\
&nbsp;
**Response Syntax**

```json
{
   "id" : "shane",
   "password" : "shaneiscool"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| id | String | 필수 | 사용자 아이디 |
| password | String | 필수 | 사용자 비밀번호 |

</details>

<details>
<summary><h2>사용자 생성</h2></summary>

사용자를 생성합니다.

### Request
\
&nbsp;
**Request Syntax**

```bash
curl -X POST http://{SERVER_URL}/api/account/member/register \
  -H "Content-Type: application/json" \
  -d '{ 
      	"id": "shane", 
        "password": "shaneiscool" 
      }'
```

| 메서드 | 요청 URL |
| --- | --- |
| POST | http://{SERVER_URL}/api/account/member/register |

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
   "id" : "shane",
   "password" : "shaneiscool"
}
```

\
&nbsp;
**Response Elements**

| 파라미터 | 타입 | 필수여부 | 설명 |
| --- | --- | --- | --- |
| id | String | 필수 | 사용자 아이디 |
| password | String | 필수 | 사용자 비밀번호 |

</details>