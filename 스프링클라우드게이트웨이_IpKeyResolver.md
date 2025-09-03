# 🌐 Spring Cloud Gateway - IP 기반 Rate Limiting 설정 가이드

Spring Cloud Gateway에서 **요청 제한(Rate Limiting)**을 클라이언트 IP 주소 기준으로 설정하는 방법을 설명합니다.

---

## 📄 IP 기반 KeyResolver 예제 코드

```java
import org.springframework.cloud.gateway.filter.ratelimit.KeyResolver;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import reactor.core.publisher.Mono;

@Configuration
public class RateLimiterConfig {

    @Bean
    public KeyResolver ipKeyResolver() {
        return exchange ->
            Mono.just(exchange.getRequest()
                              .getRemoteAddress()
                              .getAddress()
                              .getHostAddress());
    }
}
```

---

## 🔍 동작 원리 상세 설명

| 코드 라인 | 설명 |
|-----------|------|
| `@Configuration` | 해당 클래스를 Spring 설정 클래스로 지정합니다. |
| `@Bean` | 메서드의 반환 객체를 Bean으로 등록하여 Spring이 관리합니다. 이름은 `ipKeyResolver`입니다. |
| `exchange ->` | Gateway에서 요청 정보를 담고 있는 `ServerWebExchange` 객체를 람다식으로 처리합니다. |
| `getRemoteAddress()` | 요청을 보낸 클라이언트의 IP 정보를 가져옵니다. |
| `getHostAddress()` | 클라이언트 IP 주소를 문자열로 반환합니다. |
| `Mono.just(...)` | IP 주소를 비동기 반응형(`Mono`) 객체로 감싸서 반환합니다. |

---

## ⚙️ application.yml 예시

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: example-service
          uri: http://localhost:8081
          predicates:
            - Path=/api/example/**
          filters:
            - name: RequestRateLimiter
              args:
                key-resolver: "#{@ipKeyResolver}"
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

- `key-resolver`: 요청 제한에 사용할 식별 키를 지정 (`@ipKeyResolver`는 Bean 이름)
- `replenishRate`: 초당 허용할 요청 수
- `burstCapacity`: 최대 임시 허용 요청 수

---

## 🧠 요약

- `KeyResolver`는 요청을 구분하는 기준 키를 제공합니다.
- `ipKeyResolver`는 클라이언트 IP를 기준으로 요청을 제한합니다.
- Spring Cloud Gateway와 Redis를 함께 사용하면 효과적인 Rate Limiting을 구현할 수 있습니다.
