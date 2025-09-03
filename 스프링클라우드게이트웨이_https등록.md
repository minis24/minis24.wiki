
# Spring Cloud Gateway - Eureka 기반 HTTPS 서비스 라우팅 설정 가이드

본 문서는 Spring Cloud Gateway에서 Eureka를 통해 등록된 마이크로서비스로 **HTTPS 프로토콜을 이용한 라우팅**을 설정하는 방법을 설명합니다.

---

## 📌 시나리오 예시

| 컴포넌트 | 포트 | 프로토콜 | 역할 |
|----------|------|----------|------|
| Spring Cloud Gateway | 7443 | HTTP 또는 HTTPS | 클라이언트 요청 라우팅 |
| MicroServer (예: microserver-admin) | 8443 | HTTPS | 실제 서비스 대상 |
| Eureka Server | 8761 | HTTP 또는 HTTPS | 서비스 디스커버리 |

---

## 1. MicroServer 설정 – Eureka에 HTTPS 주소로 등록

HTTPS로 기동된 마이크로서비스가 Eureka에 HTTPS 주소로 등록되도록 `application.yml` 또는 `application.properties`에 다음 설정을 추가합니다:

```yaml
eureka:
  instance:
    secure-port-enabled: true
    secure-port: 8443
    secure: true
    prefer-ip-address: true
    instance-id: ${spring.application.name}:${spring.cloud.client.hostname}:${server.port}
    metadata-map:
      instanceId: ${spring.application.name}:${spring.cloud.client.hostname}:${server.port}
```

> 위 설정을 통해 Eureka에 `https://` 스킴으로 등록됩니다.

---

## 2. Gateway 라우팅 설정 – `lb://` 스킴 유지

Gateway에서는 Eureka로부터 받은 서비스 정보를 바탕으로 자동으로 HTTPS를 사용하므로, `lb://` 스킴을 그대로 사용하면 됩니다.

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: microserver-admin
          uri: lb://MICROSERVER-ADMIN
          predicates:
            - Path=/admin/**
          filters:
            - StripPrefix=1
```

> Eureka에 `secure=true`로 등록된 서비스는 Gateway가 자동으로 HTTPS로 접근합니다.

---

## 3. Eureka 등록 정보 확인

정상 등록 여부는 다음과 같은 방법으로 확인할 수 있습니다:

- **Eureka Dashboard** (`http://localhost:8761`) 접속
- `MICROSERVER-ADMIN` 항목 클릭
- 등록된 URL이 `https://...:8443` 형태인지 확인

---

## 4. (옵션) 자체 서명 인증서 사용 시 SSL 검증 우회

로컬 환경에서 자체 서명 인증서를 사용하는 경우, Gateway에서 라우팅 시 SSL 인증서 오류가 발생할 수 있습니다.  
이 경우 `WebClient`의 SSL 검증을 비활성화하는 방법도 고려할 수 있습니다.

> ❗ **운영 환경에서는 절대 사용하지 마십시오.**

```java
@Bean
public WebClient.Builder webClientBuilder() {
    return WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(
            HttpClient.create()
                .secure(sslContextSpec -> sslContextSpec.sslContext(
                    SslContextBuilder.forClient()
                        .trustManager(InsecureTrustManagerFactory.INSTANCE)
                ))
        ));
}
```

---

## ✅ 최종 확인

1. MicroServer가 Eureka에 HTTPS로 등록되었는지 확인
2. Gateway의 라우팅 설정이 `lb://서비스명`으로 되어 있는지 확인
3. Gateway를 통해 라우팅된 HTTPS 호출이 정상적으로 처리되는지 테스트

예:

```bash
curl -k https://localhost:7443/admin/hello
```

---

## 🔗 참고

- [Spring Cloud Gateway Docs](https://docs.spring.io/spring-cloud-gateway/docs/current/reference/html/)
- [Spring Cloud Eureka Docs](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-eureka-server.html)
