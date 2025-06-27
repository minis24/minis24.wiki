
# Spring WebFlux 요청 처리 흐름 가이드

이 문서는 **Spring WebFlux**의 요청 처리 흐름을 초급 개발자도 이해할 수 있도록 단계적으로 설명한 가이드입니다.  
Spring WebFlux는 리액티브 프로그래밍 모델을 기반으로 하는 논블로킹 웹 프레임워크입니다.

---

## 📌 개요

Spring WebFlux는 클라이언트 요청을 비동기적으로 처리하는 리액티브 웹 프레임워크입니다.  
Netty, Undertow, Tomcat 등의 서버 위에서 동작하며 `Mono`, `Flux`와 같은 Reactor 타입을 통해 데이터를 스트리밍 방식으로 처리합니다.

이 가이드는 Spring WebFlux의 요청 처리 흐름을 이해하고, 각 컴포넌트가 어떤 역할을 하는지 설명합니다.

---
<kbd><img width="500" src="https://github.com/user-attachments/assets/0d66bea6-d7b8-4f05-a101-a15661c7adab" style="border: 1px solid black;" /></kbd>

## 📈 전체 요청 흐름 요약

요청은 다음과 같은 단계를 거칩니다:

1. **클라이언트 요청 수신**
2. **WebFilter 체인 처리**
3. **DispatcherHandler 처리**
4. **Handler 조회 및 실행**
5. **결과 처리 및 응답 반환**

아래는 이를 구체화한 단계별 설명입니다.

---

## 🔍 요청 흐름 상세 설명

### 1. HttpHandler - 요청 수신
- 클라이언트가 요청을 보내면, Netty 등의 서버 엔진을 통해 요청이 전달됨
- WebFlux의 최상위 진입점은 `HttpHandler`
- 다양한 서버에서 동일하게 동작할 수 있도록 추상화된 역할 수행
- `ServerHttpRequest`, `ServerHttpResponse`가 포함된 `ServerWebExchange` 객체를 생성

### 2. WebFilter - 필터 체인 처리
- `ServerWebExchange`는 여러 `WebFilter`를 거침
- 보안, 로깅, 인증 등의 사전 처리 수행
- 필터 체인을 통과한 후 DispatcherHandler로 전달

### 3. DispatcherHandler - 요청 처리의 핵심
- Spring MVC의 `DispatcherServlet`과 유사한 역할
- 등록된 `HandlerMapping`을 순회하며 요청에 맞는 핸들러 탐색  
  ```java
  Flux.fromIterable(handlerMappings)
      .concatMap(getHandler)
  ```

### 4. Handler 조회
- `HandlerMapping`을 통해 요청을 처리할 수 있는 핸들러 조회

### 5. HandlerAdapter - 핸들러 실행 위임
- 조회된 핸들러의 실행은 `HandlerAdapter`가 담당
- 핸들러는 `Mono` 또는 `Flux` 타입으로 응답 데이터 반환

### 6. Handler 실행
- 컨트롤러 또는 `HandlerFunction`에서 요청 처리
- 비동기 방식으로 작업 실행
  ```java
  flatMap(invokeHandler)
  ```

### 7. 응답 결과 핸들링
- 핸들러에서 리턴된 결과는 `HandlerResultHandler`가 처리
- View 렌더링 또는 JSON 직렬화 등 응답 형식에 맞춰 처리

### 8. 응답 반환
- 처리된 응답 데이터를 클라이언트로 리턴
  ```java
  flatMap(handleResult)
  ```

---

## 🧩 주요 컴포넌트 설명

| 컴포넌트 | 설명 |
|----------|------|
| `HttpHandler` | WebFlux의 요청 처리 시작점. 다양한 서버 구현에 독립적 |
| `ServerWebExchange` | 요청과 응답, 세션 등을 포함하는 추상 객체 |
| `WebFilter` | 보안, 인증, 로깅 등 요청 전후 필터 처리 |
| `DispatcherHandler` | 전체 요청 처리 흐름의 핵심 제어기 |
| `HandlerMapping` | URL과 핸들러를 매핑 |
| `HandlerAdapter` | 핸들러 실행 로직을 추상화 |
| `HandlerResultHandler` | 핸들러 실행 결과를 View나 JSON으로 변환 |
| `Mono`, `Flux` | 응답 결과를 감싸는 Reactor 타입 (1개 vs 여러 개 스트림) |

---

## ⚠️ 유의사항

- 컨트롤러에서 응답 데이터를 리턴한다고 표현하지만, 실제로는 `Mono` 또는 `Flux` 타입이므로 **즉시 실행되지 않음**
- Reactor는 **지연 실행(Lazy Execution)** 기반이며, **subscribe** 시점에 실제 작업 수행됨

---

## 📚 참고 사항

- Spring WebFlux는 블로킹 처리가 금지되어 있으므로 DB, 파일 IO, API 호출 등도 리액티브 방식으로 처리 필요
- 동기 코드 사용 시 시스템 성능 저하 위험 있음

---

이 문서는 WebFlux 흐름을 이해하고 리액티브 프로그래밍 기반의 백엔드 애플리케이션을 구현하는 데 도움을 주기 위해 작성되었습니다.
