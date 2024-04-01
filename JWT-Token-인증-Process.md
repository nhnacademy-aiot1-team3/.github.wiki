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

# 예제 코드

## Gateway에서 처리 시

**AuthenticationFilter.java**

```java
package com.rd.spring.gateway.config;

import io.jsonwebtoken.Claims;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.cloud.gateway.filter.GatewayFilter;
import org.springframework.cloud.gateway.filter.GatewayFilterChain;
import org.springframework.http.HttpStatus;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.stereotype.Component;
import org.springframework.web.server.ServerWebExchange;
import reactor.core.publisher.Mono;

@RefreshScope
@Component
public class AuthenticationFilter implements GatewayFilter {

    private final RouterValidator routerValidator;
    private final JwtUtil jwtUtil;

    @Autowired
    public AuthenticationFilter(RouterValidator routerValidator, JwtUtil jwtUtil) {
        this.routerValidator = routerValidator;
        this.jwtUtil = jwtUtil;
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest();

        if (routerValidator.isSecured.test(request)) {
            if (this.isAuthMissing(request)) {
                return this.onError(exchange, HttpStatus.UNAUTHORIZED);
            }

            final String token = this.getAuthHeader(request);

            if (jwtUtil.isInvalid(token)) {
                return this.onError(exchange, HttpStatus.FORBIDDEN);
            }

            this.updateRequest(exchange, token);
        }
        return chain.filter(exchange);
    }

    private Mono<Void> onError(ServerWebExchange exchange, HttpStatus httpStatus) {
        ServerHttpResponse response = exchange.getResponse();
        response.setStatusCode(httpStatus);
        return response.setComplete();
    }

    private String getAuthHeader(ServerHttpRequest request) {
        return request.getHeaders().getOrEmpty("Authorization").get(0);
    }

    private boolean isAuthMissing(ServerHttpRequest request) {
        return !request.getHeaders().containsKey("Authorization");
    }

    private void updateRequest(ServerWebExchange exchange, String token) {
        Claims claims = jwtUtil.getAllClaimsFromToken(token);
        exchange.getRequest().mutate()
                .header("email", String.valueOf(claims.get("email")))
                .build();
    }
}
```

이 코드는 Spring Cloud Gateway에서 사용되는 인증 필터를 구현한 것입니다. 이 필터는 클라이언트 요청이 보안된 엔드포인트에 접근할 때 JWT(JSON Web Token)를 사용하여 인증을 수행합니다.

코드의 주요 부분은 다음과 같습니다:

1. `AuthenticationFilter` 클래스는 `GatewayFilter` 인터페이스를 구현하고 있습니다. 이는 Spring Cloud Gateway에서 필터를 정의하기 위한 것입니다.

2. 필터는 `RouterValidator`와 `JwtUtil`이라는 두 가지 종속성을 가지고 있습니다. 이들은 인증 및 JWT 관련 로직을 수행하는 데 사용됩니다.

3. `filter` 메서드는 클라이언트 요청이 보안된 엔드포인트로 가는 경우 실행됩니다. 요청이 보안된 엔드포인트인지 확인한 후, 인증 헤더가 누락되었는지 확인합니다. 인증 헤더가 누락된 경우 401 Unauthorized 상태 코드를 반환하고, JWT가 유효하지 않은 경우 403 Forbidden 상태 코드를 반환합니다. 그렇지 않은 경우 요청 헤더에 JWT에서 추출한 이메일 정보를 추가하여 다음 필터 체인을 진행합니다.

4. `onError`, `getAuthHeader`, `isAuthMissing`, `updateRequest` 메서드는 필터 로직을 보조하기 위한 메서드입니다. `onError`는 오류 응답을 생성하고, `getAuthHeader`는 요청에서 인증 헤더를 가져옵니다. `isAuthMissing`는 요청이 인증 헤더를 포함하는지 확인하고, `updateRequest`는 요청 헤더에 이메일 정보를 추가합니다.

이 코드는 Spring Cloud Gateway에서 보안 인증을 구현하는 일반적인 방법을 보여주고 있습니다.

\
&nbsp;
**GatewayConfig.java**

```java
package com.rd.spring.gateway.config;

import lombok.RequiredArgsConstructor;
import org.springframework.cloud.gateway.route.RouteLocator;
import org.springframework.cloud.gateway.route.builder.RouteLocatorBuilder;
import org.springframework.cloud.netflix.hystrix.EnableHystrix;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableHystrix
@RequiredArgsConstructor
public class GatewayConfig {

    private final AuthenticationFilter filter;

    @Bean
    public RouteLocator routes(RouteLocatorBuilder builder) {
        return builder.routes()
                .route("cars-service", r -> r.path("/cars/**")
                        .filters(f -> f.filter(filter))
                        .uri("lb://cars-service"))

                .route("auth-service", r -> r.path("/auth/**")
                        .filters(f -> f.filter(filter))
                        .uri("lb://auth-service"))
                .build();
    }

}
```

이 코드는 Spring Cloud Gateway의 라우트를 구성하는 클래스입니다. 라우트를 구성하여 들어오는 요청을 적절한 서비스로 전달하고, 필터를 적용하여 인증을 수행합니다.
이 코드에서 주요한 점은 다음과 같습니다.

1. GatewayConfig 클래스는 @Configuration 어노테이션으로 Spring Bean 구성 클래스임을 선언합니다.

2. @EnableHystrix 어노테이션은 Hystrix 기능을 활성화합니다. 이는 서비스 간 통신 중에 발생할 수 있는 장애를 처리하기 위한 것입니다.

3. @RequiredArgsConstructor 어노테이션은 Lombok을 사용하여 생성자를 생성합니다. 이 생성자는 필수적으로 주입되어야 하는 AuthenticationFilter를 받습니다.

4. routes 메서드는 RouteLocator를 빌드하는 빌더를 생성합니다. 이 라우터 빌더를 사용하여 각 라우트를 정의합니다.

5. route 메서드를 사용하여 각 서비스에 대한 라우트를 정의합니다. 여기서는 /cars/** 경로를 가진 요청을 cars-service로 라우팅하고, /auth/** 경로를 가진 요청을 auth-service로 라우팅합니다. 각 라우트에는 filter를 적용하여 인증 필터를 적용합니다.

이 코드는 Spring Cloud Gateway를 사용하여 서비스 간의 라우팅을 구성하고, 인증 필터를 적용하는 예제입니다.

\
&nbsp;
**RouterValidator.java**

```java
package com.rd.spring.gateway.config;

import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.function.Predicate;

@Component
public class RouterValidator {

    public static final List<String> openApiEndpoints = List.of(
            "/auth/register"
    );

    public Predicate<ServerHttpRequest> isSecured =
            request -> openApiEndpoints
                    .stream()
                    .noneMatch(uri -> request.getURI().getPath().contains(uri));

}
```

이 코드는 Spring Cloud Gateway에서 요청의 보안 여부를 확인하기 위한 라우터 유효성 검사기를 구현한 것입니다. 여기서는 몇 가지 엔드포인트가 보안되어 있고, 그 외의 엔드포인트는 공개되어 있다고 가정합니다.

이 코드에서 중요한 부분은 다음과 같습니다.

1. RouterValidator 클래스는 @Component 어노테이션을 사용하여 Spring Bean으로 등록됩니다. 이는 Spring 컨텍스트에서 이 클래스의 인스턴스를 사용할 수 있도록 합니다.

2. openApiEndpoints는 공개된 API 엔드포인트의 목록을 나타냅니다. 여기서는 "/auth/register" 엔드포인트가 공개되어 있다고 가정합니다.

3. isSecured 필드는 ServerHttpRequest를 입력으로 받아서 해당 요청이 보안되어 있는지 여부를 확인하는 Predicate를 정의합니다. 이 Predicate는 요청의 URI 경로가 openApiEndpoints에 포함되어 있지 않은 경우를 확인하여 보안된 요청으로 간주합니다.

이 코드는 Spring Cloud Gateway에서 요청의 보안 여부를 확인하기 위한 유효성 검사기를 구현한 예제입니다.

### 요약

1. AuthenticationFilter는 /auth/register를 제외한 모든 요청에 적용됩니다.
2. 적절한 권한 없이 보안 리소스에 요청이 있는 경우 게이트웨이는 이를 거부합니다.
3. 적절한 권한을 가진 보안 리소스에 요청이 있는 경우 게이트웨이는 JWT를 검증하고 새 전자 메일 헤더를 추가하여 전자 메일을 추출하고 변경 요청을 관련 마이크로서비스로 리디렉션합니다.