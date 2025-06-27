
# Spring WebFlux DispatcherHandler 이해 가이드

이 문서는 초급 개발자가 Spring WebFlux의 핵심 구성 요소 중 하나인 `DispatcherHandler`를 쉽게 이해할 수 있도록 설명합니다.

---

## 1. DispatcherHandler란?

- `DispatcherHandler`는 Spring WebFlux에서 **Front Controller** 역할을 수행하는 클래스입니다.
- Spring MVC의 `DispatcherServlet`과 같은 역할을 하며, **요청을 중앙에서 받아 적절한 컴포넌트에 분배**합니다.
- `WebHandler` 인터페이스를 구현한 클래스이며, WebFlux에서 요청을 처리하는 **핵심 진입점**입니다.

---

## 2. DispatcherHandler의 초기화 과정

`DispatcherHandler`는 Spring Bean으로 등록되며, 초기화 시 다음과 같은 컴포넌트를 검색합니다.

- `HandlerMapping`: 요청을 어떤 핸들러가 처리할지 결정하는 매핑 정보
- `HandlerAdapter`: 핸들러를 실제로 실행시켜주는 컴포넌트
- `HandlerResultHandler`: 핸들러가 리턴한 결과를 클라이언트 응답으로 변환

> 이 과정은 `initStrategies(ApplicationContext)` 메서드를 통해 수행됩니다.

---

## 3. 요청 처리 흐름 (handle 메서드 기준)

### 단계별 흐름 설명

1. **요청 수신 (`handle` 메서드 호출)**  
   `ServerWebExchange` 객체를 받아 요청 처리를 시작합니다.

2. **Handler 조회 (`getHandler()` 호출)**  
   등록된 `HandlerMapping` 목록을 Flux로 순회하면서, 가장 먼저 매핑되는 핸들러를 찾습니다.

3. **핸들러 실행 (`invokeHandler()` 호출)**  
   찾은 핸들러를 실행 가능한 `HandlerAdapter`를 통해 비동기 방식으로 호출합니다.

4. **결과 처리 (`handleResult()` 호출)**  
   핸들러에서 반환된 결과(`HandlerResult`)를 `HandlerResultHandler`가 처리하여 최종적으로 응답을 생성합니다.

---

## 4. 실제 코드 흐름 요약

- `DispatcherHandler`는 `ApplicationContext`를 통해 각종 핸들러 목록을 자동으로 로딩합니다.
- `handle()` → `getHandler()` → `invokeHandler()` → `handleResult()` 순서대로 요청을 처리합니다.
- 모든 과정은 `Mono` 또는 `Flux`를 이용한 **리액티브 방식**으로 처리됩니다.

---

## 5. 추가 참고

- `DispatcherHandler`는 **즉시 결과를 반환하지 않고**, `Mono<HandlerResult>`와 같은 **리액티브 시퀀스**를 반환합니다.
- 이는 실제 데이터가 바로 처리되는 것이 아닌, **지연 실행(Deferred Execution)** 된다는 점에 유의해야 합니다.

---

## 6. 도식 요약

```
Client Request
      ↓
[HttpHandler]
      ↓
[WebFilter Chain]
      ↓
[DispatcherHandler]
    ├─ getHandler()        ← HandlerMapping 목록에서 조회
    ├─ invokeHandler()     ← HandlerAdapter를 통해 실행
    └─ handleResult()      ← HandlerResultHandler를 통해 응답 생성
      ↓
Client Response
```

---

이 문서를 통해 `DispatcherHandler`의 역할과 요청 흐름을 충분히 이해하고, WebFlux 기반의 요청 처리 방식을 효과적으로 활용할 수 있기를 바랍니다.
