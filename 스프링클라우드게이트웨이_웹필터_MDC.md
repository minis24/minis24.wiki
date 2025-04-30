# WebFlux 환경에서 Reactor Context 기반 MDC 연동 가이드

이 문서는 WebFlux 기반 애플리케이션에서 `TRACE_ID`를 MDC에 동기화하여 로그에 출력되도록 구성하는 방법을 설명합니다.

---

## ✅ 개요

Spring WebFlux는 리액티브 프로그래밍 기반으로 작동하며, 전통적인 `ThreadLocal` 기반의 `MDC`가 제대로 동작하지 않습니다.
따라서 **Reactor Context**를 통해 로그 추적 ID(`TRACE_ID`)를 관리해야 하며, 이를 `MDC`에 연동하여 로그에 출력하는 별도의 처리가 필요합니다.

---

## 🔧 전제 조건

- Spring Boot 3.x 이상
- Logback 사용 중
- `TRACE_ID`를 로그 패턴에 출력하도록 구성

### logback.xml 설정 예시
```xml
<property name="STDOUT_LOG_PATTERN"
          value="[%d{yyyy-MM-dd HH:mm:ss:SSS}][%clr(%-5level)][%10contextName:%clr(${PID:-}){magenta}][%clr(%-40.40logger){yellow} :at %clr(%-4L){cyan}][%clr(%X{TRACE_ID}){green}] %clr(:){blue} %msg%n"/>
```

---

## ✅ 최종 구현 예시: `WebFilter` 기반 TRACE_ID MDC 연동

```java
@Component
@Slf4j
public class ReactiveGatewayMDCFilter implements WebFilter, Ordered {

    private static final String TRACE_ID_KEY = "TRACE_ID";

    @Override
    public int getOrder() {
        return -100; // 가장 먼저 실행되게
    }

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        String traceId = UUID.randomUUID().toString().replace("-", "").substring(0, 16);

        return chain.filter(exchange)
            .transformDeferredContextual((mono, context) -> {
                return mono
                    .doFirst(() -> {
                        // MDC에 traceId 세팅 및 로그 출력
                        MDC.put(TRACE_ID_KEY, traceId);
                        log.info("✅ MDC Trace ID SET: {}", MDC.get(TRACE_ID_KEY));
                    })
                    .doFinally(signal -> {
                        log.info("✅ MDC Trace ID REMOVE");
                        MDC.remove(TRACE_ID_KEY);
                    });
            })
            .contextWrite(context -> context.put(TRACE_ID_KEY, traceId));
    }
}
```

---

## 🧪 로그 예시

```
✅ MDC Trace ID SET: 3f5a1e22a8f041cf
2025-04-29 18:20:01.245 [INFO ] [ReactiveGatewayMDCFilter           :at 37  ][3f5a1e22a8f041cf] : Request received
...
✅ MDC Trace ID REMOVE
```

---

## ⚠️ 주의사항

- `MDC.put()`은 Reactor 체인의 실행 시점 바로 직전에 호출되어야 합니다.
- `contextWrite()`만으로는 MDC에 값이 자동 세팅되지 않으며, 반드시 `transformDeferredContextual()`을 통해 값을 `MDC.put()` 해야 합니다.
- `flatMap(deferContextual(...))` 방식은 MDC 연동 시점이 늦어 `log.info(...)`보다 먼저 실행되지 않을 수 있으므로 지양해야 합니다.

---

## ✅ 결론

WebFlux에서 TRACE_ID 기반의 로그 추적 기능을 정상적으로 구현하려면:

- Reactor Context에서 TRACE_ID를 관리하고
- transformDeferredContextual()를 통해 MDC에 동기화하며
- logback.xml에서 `%X{TRACE_ID}`를 활용해야 합니다.

이를 통해 리액티브 환경에서도 정확한 로그 추적이 가능해집니다.
