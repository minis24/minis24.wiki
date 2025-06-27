
# Spring WebFlux: HttpHandler에서 WebHandler로의 흐름 이해 가이드

이 문서는 **Spring WebFlux**의 요청 처리 흐름 중, `HttpHandler`에서 `WebHandler`로 요청이 전달되는 과정을 초급 개발자도 쉽게 이해할 수 있도록 설명한 가이드입니다.

---

## 🧭 개요

Spring WebFlux는 리액티브(비동기 논블로킹) 방식으로 웹 요청을 처리하는 프레임워크입니다.  
그 중심에 있는 **요청 처리 흐름**은 다음과 같은 순서를 따릅니다:

```
Client Request → HttpHandler → WebFilter 체인 → DispatcherHandler(WebHandler)
```

이 흐름을 이해하는 것이 WebFlux 기반의 서비스를 올바르게 개발하는 첫걸음입니다.

---

## 1️⃣ HttpHandler: 요청 처리의 시작점

- `HttpHandler`는 Spring WebFlux의 최상위 요청 처리 추상화입니다.
- HTTP 서버 (예: Netty, Tomcat 등)에서 들어온 요청을 가장 먼저 받습니다.
- 서버로부터 받은 **ServerHttpRequest**와 **ServerHttpResponse**를 처리합니다.
- 직접적으로 **WebHandler**를 호출하지 않고, 어댑터를 통해 연결됩니다.

> 즉, 서버 입장에서의 첫 진입점이며, 이후 WebFilter 체인과 DispatcherHandler를 호출하는 역할의 시작점입니다.

---

## 2️⃣ HttpWebHandlerAdapter: HttpHandler와 WebHandler를 연결하는 다리

- `HttpWebHandlerAdapter`는 `HttpHandler`의 구현체입니다.
- 내부적으로 `WebHandler`를 **의존성 주입**으로 받아서 요청을 전달합니다.
- 이 클래스는 ServerHttpRequest와 ServerHttpResponse를 받아, 고수준의 **ServerWebExchange** 객체로 변환합니다.

```java
public class HttpWebHandlerAdapter implements HttpHandler {
    private final WebHandler webHandler;

    public Mono<Void> handle(ServerHttpRequest request, ServerHttpResponse response) {
        ServerWebExchange exchange = createExchange(request, response);
        return webHandler.handle(exchange);
    }
}
```

---

## 3️⃣ FilteringWebHandler: WebFilter 체인 처리

- `FilteringWebHandler`는 WebFilter들이 연결된 **WebHandler의 구현체**입니다.
- `HttpWebHandlerAdapter`가 호출한 이 핸들러는 WebFilter들을 순서대로 실행합니다.
- WebFilter는 인증, 로깅, 보안 등 사전 작업을 처리합니다.

```java
WebFilterChain chain = (exchange) -> dispatcherHandler.handle(exchange);
```

- 마지막 WebFilter에서 `DispatcherHandler`로 요청이 전달됩니다.

---

## 4️⃣ DispatcherHandler: 요청 처리의 핵심

- WebHandler의 핵심 구현체입니다.
- Spring MVC의 `DispatcherServlet`과 유사한 역할을 합니다.
- 요청에 맞는 `HandlerMapping`을 조회하고, 핸들러를 실행합니다.
- 실행된 결과는 `HandlerResultHandler`를 통해 응답으로 변환됩니다.

---

## 🧠 "HttpHandler가 WebHandler를 호출한다"는 말의 의미

이 문장은 실제로 다음과 같은 계층을 의미합니다:

```
HttpHandler (HttpWebHandlerAdapter)
   ↳ FilteringWebHandler (WebFilter 체인)
       ↳ DispatcherHandler (WebHandler)
```

따라서 **HttpHandler가 WebHandler를 직접 호출하지는 않지만**,  
중간에 어댑터와 필터 체인을 통해 **최종적으로 WebHandler로 요청이 위임**되는 구조입니다.

---

## 🧩 핵심 컴포넌트 요약

| 컴포넌트 | 역할 |
|----------|------|
| `HttpHandler` | 서버 요청을 받는 가장 낮은 수준의 추상화 |
| `HttpWebHandlerAdapter` | HttpHandler 구현체, WebHandler 호출을 담당 |
| `WebFilter` | 요청에 대한 공통 처리 수행 (보안, 로깅 등) |
| `FilteringWebHandler` | WebFilter들을 연결하는 WebHandler 구현체 |
| `DispatcherHandler` | WebHandler 구현체로, 실제 비즈니스 로직을 처리 |

---

## 📌 요약 흐름도

```
클라이언트 요청
      ↓
Netty 서버
      ↓
HttpHandler (HttpWebHandlerAdapter)
      ↓
ServerWebExchange 생성
      ↓
FilteringWebHandler (WebFilter 체인)
      ↓
DispatcherHandler (WebHandler)
      ↓
핸들러 실행 → 응답 반환
```

---

## ✅ 마무리 정리

- `HttpHandler`는 직접 WebHandler를 호출하진 않지만, 결과적으로 그 호출을 **시작**합니다.
- 실제 호출은 `HttpWebHandlerAdapter → FilteringWebHandler → DispatcherHandler`를 거쳐 진행됩니다.
- 이 구조 덕분에 Spring WebFlux는 유연하고 확장 가능한 비동기 처리를 구현할 수 있습니다.

---

이해가 되었다면 이제 WebFlux의 각 계층에 자신의 로직(WebFilter, Controller 등)을 구현하여 확장해 나갈 수 있습니다.
