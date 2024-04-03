![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/141386540/9aa145c3-2590-43a8-b0ad-0bf7853e2471)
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
ex.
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