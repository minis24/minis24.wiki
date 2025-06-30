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
Spring WebFlux의 `DispatcherHandler`는 요청을 처리하기 위해 다양한 전략(Strategy) 객체를 사용합니다.  
`initStrategies(ApplicationContext context)` 메서드는 이러한 전략 컴포넌트들을 **Spring ApplicationContext**에서 초기화하는 역할을 합니다.

#### 📌 메서드 시그니처

```java
protected void initStrategies(ApplicationContext context)
```

- Spring의 `ApplicationContext`에서 필요한 전략 컴포넌트(빈)를 찾아 등록합니다.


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

#### 1️⃣ HandlerMapping Bean 초기화

```java
Map<String, HandlerMapping> mappingBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
    context, HandlerMapping.class, true, false);
this.handlerMappings = Collections.unmodifiableList(new ArrayList<>(mappingBeans.values()));
AnnotationAwareOrderComparator.sort(this.handlerMappings);
```

- **HandlerMapping**: 클라이언트 요청 URL과 핸들러(Controller 메서드 등)를 매핑하는 역할.
- `beansOfTypeIncludingAncestors`: 조상 컨텍스트까지 포함해 `HandlerMapping` 타입의 모든 Bean을 검색.
- `unmodifiableList`: 리스트를 불변으로 만들어 외부 수정 방지.
- `AnnotationAwareOrderComparator.sort`: @Order 애노테이션 순서에 따라 정렬.



#### 2️⃣ HandlerAdapter Bean 초기화

```java
Map<String, HandlerAdapter> adapterBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
    context, HandlerAdapter.class, true, false);
this.handlerAdapters = new ArrayList<>(adapterBeans.values());
AnnotationAwareOrderComparator.sort(this.handlerAdapters);
```

- **HandlerAdapter**: 실제 핸들러를 어떻게 실행할지 정의하는 어댑터.
  - 예: 어노테이션 기반 컨트롤러, 함수형 라우터 등 각 핸들러 유형에 따라 다름.
- 마찬가지로 리스트 수집 후 정렬.



#### 3️⃣ HandlerResultHandler Bean 초기화

```java
Map<String, HandlerResultHandler> resultBeans = BeanFactoryUtils.beansOfTypeIncludingAncestors(
    context, HandlerResultHandler.class, true, false);
this.resultHandlers = new ArrayList<>(resultBeans.values());
AnnotationAwareOrderComparator.sort(this.resultHandlers);
```

- **HandlerResultHandler**: 핸들러가 반환한 결과(`HandlerResult`)를 최종 HTTP 응답으로 렌더링하는 컴포넌트.
  - 예: @ResponseBody, ServerResponse 등을 처리.



#### ✅ 요약 정리

| 전략 컴포넌트       | 역할 설명 |
|-------------------|-----------|
| `HandlerMapping`        | 요청 URL → 핸들러 매핑 |
| `HandlerAdapter`        | 핸들러 실행 방법 결정 (어댑터 역할) |
| `HandlerResultHandler`  | 핸들러 실행 결과 → 응답 변환 |

이 세 전략은 DispatcherHandler가 실행될 때 `ApplicationContext`에서 자동으로 검색되어 사용됩니다.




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

