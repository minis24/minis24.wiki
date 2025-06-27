# DispatcherHandler 처리 흐름 가이드

Spring WebFlux의 핵심 컴포넌트인 `DispatcherHandler`의 동작 방식에 대해 초급 개발자도 이해할 수 있도록 단계별로 설명한 가이드입니다.

---

## 1. DispatcherHandler란?

`DispatcherHandler`는 Spring WebFlux에서 모든 HTTP 요청을 처리하는 **중앙 컨트롤러(Front Controller)** 역할을 합니다.

- Spring MVC의 `DispatcherServlet`과 유사한 역할을 합니다.
- `WebHandler` 인터페이스의 구현체로, WebFlux의 핵심 처리 흐름을 담당합니다.

## 2. DispatcherHandler 주요 책임

1. ApplicationContext에서 다음 빈을 탐색하여 초기화합니다:
   - `HandlerMapping`
   - `HandlerAdapter`
   - `HandlerResultHandler`
2. 요청을 받아 적절한 핸들러를 찾고(`HandlerMapping`),
3. 핸들러를 실행하고(`HandlerAdapter`),
4. 결과를 응답으로 처리합니다(`HandlerResultHandler`).

---

## 3. DispatcherHandler 주요 코드 분석

### 3.1 클래스 선언부

```java
public class DispatcherHandler implements WebHandler, PreFlightRequestHandler, ApplicationContextAware {
    @Nullable private List<HandlerMapping> handlerMappings;
    @Nullable private List<HandlerAdapter> handlerAdapters;
    @Nullable private List<HandlerResultHandler> resultHandlers;
```

- `WebHandler`: WebFlux의 요청 처리 인터페이스
- `ApplicationContextAware`: Spring 컨텍스트를 전달받기 위해 구현

### 3.2 setApplicationContext()

```java
@Override
public void setApplicationContext(ApplicationContext applicationContext) {
    initStrategies(applicationContext);
}
```

- 스프링 컨텍스트가 주입되면 내부 전략(핸들러들)을 초기화합니다.

---

## 4. DispatcherHandler 내부 흐름 단계별 설명

### 4.1 전략 초기화 단계 (initStrategies)

```java
protected void initStrategies(ApplicationContext context) {
    Map<String, HandlerMapping> mappingBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
        context, HandlerMapping.class, true, false);
    this.handlerMappings = Collections.unmodifiableList(new ArrayList<>(mappingBeans.values()));
    AnnotationAwareOrderComparator.sort(this.handlerMappings);

    Map<String, HandlerAdapter> adapterBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
        context, HandlerAdapter.class, true, false);
    this.handlerAdapters = new ArrayList<>(adapterBeans.values());
    AnnotationAwareOrderComparator.sort(this.handlerAdapters);

    Map<String, HandlerResultHandler> resultBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
        context, HandlerResultHandler.class, true, false);
    this.resultHandlers = new ArrayList<>(resultBeans.values());
    AnnotationAwareOrderComparator.sort(this.resultHandlers);
}
```

- `ApplicationContext`에서 필요한 전략 객체들을 찾아 필드에 설정합니다.

### 4.2 요청 처리 시작 (handle)

```java
@Override
public Mono<Void> handle(ServerWebExchange exchange) {
    if (this.handlerMappings == null) return createNotFoundError();
    return Flux.fromIterable(this.handlerMappings)
        .concatMap(mapping -> mapping.getHandler(exchange))
        .switchIfEmpty(createNotFoundError())
        .flatMap(handler -> handleRequestWith(exchange, handler))
        .onErrorResume(ex -> handleResultMono(exchange, Mono.error(ex)))
        .flatMap(result -> handleResult(exchange, result, "Handler " + result.getHandler()));
}
```

- 등록된 `HandlerMapping` 중에서 요청에 매핑되는 핸들러를 찾고,
- 해당 핸들러로 요청을 처리한 뒤,
- 그 결과를 응답으로 변환합니다.

### 4.3 핸들러 실행 (handleRequestWith)

```java
private Mono<Void> handleRequestWith(ServerWebExchange exchange, Object handler) {
    if (this.handlerAdapters != null) {
        for (HandlerAdapter adapter : this.handlerAdapters) {
            if (adapter.supports(handler)) {
                Mono<HandlerResult> resultMono = adapter.handle(exchange, handler);
                return handleResultMono(exchange, resultMono);
            }
        }
    }
    return Mono.error(new IllegalStateException("No HandlerAdapter: " + handler));
}
```

- 핸들러에 맞는 `HandlerAdapter`를 찾아 실행합니다.

### 4.4 핸들러 결과 처리 (handleResultMono)

```java
private Mono<Void> handleResultMono(ServerWebExchange exchange, Mono<HandlerResult> resultMono) {
    if (this.handlerAdapters != null) {
        for (HandlerAdapter adapter : this.handlerAdapters) {
            if (adapter instanceof DispatchExceptionHandler) {
                resultMono = resultMono.onErrorResume(ex -> ((DispatchExceptionHandler) adapter)
                    .handleError(exchange, ex));
            }
        }
    }
    return resultMono.flatMap(result -> handleResult(exchange, result, "Handler " + result.getHandler()));
}
```

### 4.5 결과를 최종 응답으로 변환 (handleResult)

```java
private Mono<Void> handleResult(ServerWebExchange exchange, HandlerResult handlerResult, String description) {
    if (this.resultHandlers != null) {
        for (HandlerResultHandler resultHandler : this.resultHandlers) {
            if (resultHandler.supports(handlerResult)) {
                return resultHandler.handleResult(exchange, handlerResult).checkpoint(description);
            }
        }
    }
    return Mono.error(new IllegalStateException("No HandlerResultHandler for " + handlerResult.getReturnValue()));
}
```

- 핸들러의 반환 결과를 `HandlerResultHandler`를 통해 응답으로 변환합니다.

---

## 5. 전체 흐름 요약 (도식적으로)

```
HTTP 요청
   ↓
HttpHandler (Netty 등에서 전달)
   ↓
HttpWebHandlerAdapter
   ↓
FilteringWebHandler (WebFilter 실행)
   ↓
DispatcherHandler
   ① HandlerMapping에서 Handler 찾기
   ② HandlerAdapter로 Handler 실행
   ③ HandlerResultHandler로 결과 렌더링
   ↓
HTTP 응답
```

---

## 6. 마무리 정리

- DispatcherHandler는 WebFlux의 Front Controller입니다.
- 요청 → 핸들러 찾기 → 실행 → 결과 응답의 전체 플로우를 조율합니다.
- WebFlux 구조를 이해하려면 DispatcherHandler의 역할을 파악하는 것이 핵심입니다.

---

> 📌 관련된 필터 체인이나 HttpWebHandlerAdapter 등의 흐름도 함께 다루면 WebFlux 전반 흐름 이해에 큰 도움이 됩니다.

