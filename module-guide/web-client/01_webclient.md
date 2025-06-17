# 🛡️ Spring Boot WebClient HTTPS(SSL) 연결 가이드

> Spring Boot에서 `WebClient`를 사용하여 HTTPS(SSL) 통신을 구현하는 방법을 안내합니다.  
> 공인 인증서와 자체 서명(Self-signed) 인증서 모두 대응할 수 있도록 설명합니다.

---

## 📦 1. 의존성 설정

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

---

## 🔐 2. 자체 서명 인증서 허용 WebClient 설정

> 개발 또는 테스트 용도로만 사용하세요. 운영 환경에서는 보안상 **절대 사용하지 마세요.**

### ✅ WebClientConfig.java

```java
import io.netty.handler.ssl.SslContextBuilder;
import io.netty.handler.ssl.util.InsecureTrustManagerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient insecureWebClient() throws Exception {
        HttpClient httpClient = HttpClient.create()
                .secure(sslContextSpec -> sslContextSpec.sslContext(
                        SslContextBuilder
                                .forClient()
                                .trustManager(InsecureTrustManagerFactory.INSTANCE)
                                .build()
                ));

        return WebClient.builder()
                .baseUrl("https://self-signed.example.com")
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .defaultHeader("Content-Type", "application/json")
                .build();
    }
}
```

---

## 🔐 3. 운영 환경: 인증서 등록 방식

운영 환경에서는 인증서를 JDK에 등록하거나, `trustStore`를 별도로 설정합니다.

### ✅ 인증서 등록 (JKS)

```bash
# 인증서 등록 (server.crt → truststore.jks)
keytool -import -alias mycert -file server.crt -keystore truststore.jks
```

### ✅ JVM 옵션 등록

```bash
-Djavax.net.ssl.trustStore=truststore.jks
-Djavax.net.ssl.trustStorePassword=changeit
```

※ 이 방식은 WebClient에 별도 SSL 설정 없이 동작합니다.

---

## 🧪 4. WebClient 사용 예시

```java
@Service
@RequiredArgsConstructor
public class SecureApiService {

    private final WebClient insecureWebClient;

    public Mono<String> callSecureApi() {
        return insecureWebClient.get()
                .uri("/secure-data")
                .retrieve()
                .bodyToMono(String.class)
                .doOnError(error -> {
                    System.err.println("SSL 연결 실패: " + error.getMessage());
                });
    }
}
```

---

## 🛠 5. 타임아웃 및 고급 설정 (선택)

```java
HttpClient httpClient = HttpClient.create()
        .responseTimeout(Duration.ofSeconds(5))
        .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
        .secure(ssl -> ssl.sslContext(
                SslContextBuilder.forClient()
                        .trustManager(InsecureTrustManagerFactory.INSTANCE)
        ));
```

---

## ✅ 정리

| 환경 | 방식 | 설명 |
|------|------|------|
| 개발 | `InsecureTrustManagerFactory` 사용 | 자체 서명 인증서 허용 |
| 운영 | 인증서 등록 (JKS) | 안전한 방식으로 신뢰 관리 |

---

## 📂 예시 구조

```
src
└── main
    └── java
        ├── config
        │   └── WebClientConfig.java
        └── service
            └── SecureApiService.java
```

---

## 📎 참고

- https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html#webflux-client
- https://projectreactor.io/docs/netty/release/reference/
