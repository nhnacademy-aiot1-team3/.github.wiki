# 개념

**JWT란 무엇인가?**

JSON 객체를 사용해서 토큰 자체에 정보들을 저장하고 있는 Web Token이라고 정의할 수 있다.

\
&nbsp;
**JWT의 구성**

<img src="https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/887fe45a-575e-489a-a3b6-346cb533a009" width="50%">
<img src="https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/5fe61b1f-0108-4ba6-9f1e-dd545e1cd38d" width="50%">
<img src="https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/63296fea-23c6-4cd9-808a-9cc4f75877f3" width="50%">

\
&nbsp;
**JWT의 특징**

✔️ JWT 장점

- 중앙 인증 서버
- 데이터 스토어에 대한 의존성 없음
- 시스템의 수평 확장 유리 
- Base64 URL Safe Encoding을 사용하기 때문에 URL, Cookie, Header 모두 사용 가능
 

✔️ JWT 단점

- Payload의 정보가 많아지면 네트워크 사용량(traffic) 증가하기 때문에 설계 시 주의가 필요
- 토큰이 클라이언트에 저장되므로 서버에서 클라이언트의 토큰을 조작할 수 없다.

\
&nbsp;
# 인증 처리 방식

\
&nbsp;
**1. Gateway에서 처리**

![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/d711a47c-94cb-4e6a-888d-acaecfaf6c3b)

\
&nbsp;
**2. Front에서 처리**

![image](https://github.com/nhnacademy-aiot1-team3/.github/assets/143979590/1864dd5e-8394-4f6d-9d08-29ac5301f57d)


