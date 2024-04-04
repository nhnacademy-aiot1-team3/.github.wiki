## 인증 프로세스

![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/141386540/9aa145c3-2590-43a8-b0ad-0bf7853e2471)

***

**Authorization code 주고 받기**

1. client -(A)-> User-Agent
2. User-Agent -(A)-> Authorization Server
3. Authorization Server -(C)-> User-Agent -(C)-> Client

**AccessToken 주고 받음**

4. Client -(D)-> Authorization Server
5. Authorization Server -(E)-> Client

***

## 전체적인 흐름 과정

1. 사용자가 client의 서비스에 접근한다.
2. client는 사용자에게 접근권한을 요청한다.
3. client는 사용자를 서비스 제공자와 연결한다. 서비스 제공자는 사용자에게 client가 리소스에 접근할 권한에 대해 허용 여부를 직접 질의한다.
4. (사용자가 허락했다는 가정) 서비스 제공자는 client server(backend)에게 사용자의 리소스에 접근할 수 있는 액세스 토큰과 교환할 수 있는 태그(인가 코드)를 전달한다.
5. client는 인가 코드를 이용해서 액세스 토큰을 요청한다.
6. 서비스 제공자는 인가 코드를 확인후 client server에게 액서스 토큰을 전달한다.
7. client server는 서비스 제공자가 준 액세스 토큰을 이용해서 서비스 제공자에게 필요한 리소스를 요청한다.
8. 서비스 제공자는 액세스 토큰을 확인후 client에게 리소스를 전달한다.
9. client는 전달받은 리소스를 이용해 사용자에게 서비스를 제공한다.

인가 요청 엔드포인트는 서비스 제공자의 인가 엔드포인트으로서 관련 파라미터를 URL에 포함하여 전달한다. 전달된 파라미터는 application/x-www-form-urlencoded 포맷으로 인코딩되어야 한다.

**ex) 인증 요청**
```
GET /authorize?
    client_id={client_id}&
    redirect_uri={redirect_uri}&
    response_type=code&
    scope={scope}&
    state={state} HTTP/1.1
Host: [server.example.com](http://server.example.com/)
```

* client_id: (필수) 애플리케이션의 고유한 클라이언트 ID
* redirect_uri: (선택) 서비스 제공자가 인가 요청에 대한 응답을 전달할 리다이렉션 엔드포인트
* response_type: (필수) 인가 코드 그랜트 플로우를 사용한다는 것을 나타내기 위한 파라미터. code로 셋팅되어야 한다.
* scope: (선택) 요청하는 접근 범위
* state: (권장) 옵션이지만 사용하는 것을 권장. 클라이언트의 요청과 그에 따른 콜백 간의 상태를 유지하기 위해 사용되며, 클라이언트가 서비스 제공자에게 전달하면 서비스 제공자는 이 값을 다시 응답에 포함해서 전달한다. CSRF 공격을 차단하가 위한 수단이 될 수 있다.

**ex) 인가 응답**

```
# 성공 응답 형태

HTTP/1.1 302 Found
Location: {redirect_uri}?
    code={authorize_code}&
    state={state}
```

응답 데이터로 받을 수 있는 파라미터는 다음과 같다.

* code: (필수) 액세스 토큰과 교환하는데 사용할 인가 코드
* state: (조건부 필수) 만약 state 파라미터가 인가 요청에 존대하면 그에 대한 응답에도 state 파라미터가 존재한다.

**ex) 에러 응답**

```
# 에러 응답 형태

HTTP/1.1 302 Found
Location: {redirect_uri}?
    error={error_code}&
    error_description={error_description}&
    error_uri={error_uri}&
    state={state}
```

* error: (필수) 에러 코드로서 인가 요청이 실패한 이유를 나타낸다.
* invalid_request: 요청 데이터가 잘못됨
* unauthorized_client: 클라이언트 애플리케이션이 요청을 전달할 권한이 없음
* access_denied: 사용자가 거부함
* unsupported_response_type: 잘못된 응답 유형이 사용됨.(response_type을 잘못 지정함)
* server_error: 서버 내에서 에러 발생으로 인가 요청이 처리가 안됨
* temporarily_unavailable: 인가 서버가 일시적 장애 상태
* error_description: (선택) 사람이 읽을 수 있는 형태의 에러 메시지
* error_uri: (선택) 에러에 대한 자세한 정보위 웹 문서 링크
* state: (조건부 필수)

**ex) 액세스 토큰 요청**

```
POST /token HTTP/1.1
Host: [server.exmple.com](http://server.exmple.com/)
Authorization: Basic [encoded_client_credentials]   // 클라이언트 인증
Content-type: application/x-www-form-urlencoded

grant_type=authorization_code&
     code={authorization_code}&
     redirect_uri={redirect_uri}&
     client_id={client_id}
```

* grant_type: (필수) 액세스 토큰으로 교환하고자 한다는 것을 나타기 위해 authorization_code으로 셋팅해야 한다.
* code: 인가 요청으로 받은 인가 코드 값
* redirect_uri: (조건부 필수) 인가 요청에 리다이렉션 엔드포인트가 포함되었다면 액세스 토큰 요청에도 리다이렉션 엔드포인트가 포함되어야 한다.
* client_id: 애플리케이션의 고유 클라이언트 ID

** ex) 액세스 토큰 응답 **

액세스 토큰 응답
액세스 토큰 요청과 인가 코드가 유효하다면 응답으로 액세스 토큰을 받게 된다.

**성공**

* access_token: (필수) 인가 요청의 성공으로 얻은 access_token
* token_type: 전달되는 토큰의 유형. 거의 bearer 토큰 유형.
* expires_in: (선택) 토큰의 유효기(초 단위)
* refresh_token: (선택) 액세스 토큰이 만료돼었을때 갱신을 위한 토큰
* scope: (조건부 필수) 인가된 범위와 요청된 범위가 같다면 생략될 수 있음. 다르다면 인가된 범위가 전달된다.

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache
{
    "access_token":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "token_type":"bearer",
    "refresh_token":"yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
    "expires_in":43199,
    "scope":"Basic_Profile"
}
```

***

사진 출처: https://goldenrabbit.co.kr/2023/08/07/oauth%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%9C-%EA%B5%AC%EA%B8%80-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%9D%B8%EC%A6%9D%ED%95%98%EA%B8%B0-1%ED%8E%B8/

출처: https://kimdoky.github.io/oauth/2019/05/01/oauth-serverside-flow/