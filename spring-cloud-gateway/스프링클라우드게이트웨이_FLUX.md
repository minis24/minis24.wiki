# Flux, Reactive Streams Publisher, HTTP Body Chunk

## 1. Flux란?

- `Flux`는 **Reactor** (Spring WebFlux가 사용하는 Reactive 라이브러리)에서 제공하는 핵심 타입입니다.
- 의미:  
  > **0개 이상**의 데이터를 **비동기적으로** 순차적으로 방출(emit)하는 데이터 스트림

- 간단히 말하면, `List`처럼 여러 개의 데이터를 다루지만,
  **필요할 때 하나씩 비동기적으로 보내는** 형태입니다.

- 예시:

```java
Flux.just(1, 2, 3, 4);
```

➔ 1, 2, 3, 4를 하나씩 순서대로 방출합니다.

---

## 2. Reactive Streams Publisher란?

- **Reactive Streams**는 **비동기 스트림 처리 표준 사양**입니다.
- 이 사양의 핵심 인터페이스가 바로 **Publisher**입니다.

- **Publisher 인터페이스 정의**

```java
public interface Publisher<T> {
    void subscribe(Subscriber<? super T> s);
}
```

- 역할:
  - `Publisher`: **데이터를 내보내는 주체**
  - `Subscriber`: **데이터를 받는 주체**

- `Publisher`는 **데이터를 생성해서 Subscriber에게 비동기로 전달**합니다.
- `Flux`는 바로 이 `Publisher`를 **구현한 클래스**입니다.

### Publisher-Subscriber 관계

```
[ Publisher (Flux) ] --> 데이터 --> [ Subscriber (Consumer) ]
```

---

## 3. HTTP Body와 Chunk(청크) 개념

- HTTP 본문(Body)은 일반적으로 **대용량 데이터**를 포함할 수 있습니다.
- 본문 전체를 한 번에 전송하지 않고, **여러 청크(chunk)** 로 나누어 전송할 수 있습니다.

### Chunk란?

- HTTP 본문을 나눈 **조각**입니다.
- 예를 들어, 1MB 파일을 256KB 단위로 4번에 나눠 보내는 것처럼, 데이터가 나뉘어집니다.
- 주로 **스트리밍**, **대용량 데이터 처리**에 활용됩니다.

- Flux는 이러한 **청크 하나하나**를 **`DataBuffer`** 객체로 감싸서 방출합니다.

### 예시

HTTP 요청 본문이 `"hello world"` 문자열일 경우:

- Chunk 1: `"hello "`
- Chunk 2: `"world"`

각 청크가 `DataBuffer`로 변환되고, `Flux<DataBuffer>`가 순차적으로 방출합니다.

---

## 4. 전체 처리 흐름

```
HTTP Request Body
  └── Chunk 1 ("hello ")
  └── Chunk 2 ("world")

각 Chunk → DataBuffer로 캡슐화

DataBuffer 들 → Flux<DataBuffer>로 묶임 (Publisher 역할)

Flux<DataBuffer> → WebFilter, Controller 등에서 구독(subscribe)하여 읽음
```

---

# 📌 요약

- `Flux`는 **0개 이상의 데이터를 비동기로 순차적으로 방출**하는 Reactive Streams `Publisher`입니다.
- HTTP 요청 본문은 여러 **청크(조각)** 로 분할되며, 각각의 청크는 `DataBuffer`로 표현됩니다.
- 이 `DataBuffer`들을 **`Flux<DataBuffer>`** 형태로 다루어 비동기적으로 처리합니다.

---

# 🚀 참고: 더 깊게 들어가 보고 싶다면?

- Chunked Transfer Encoding (HTTP 1.1)
- Project Reactor 공식 문서: https://projectreactor.io/
- Reactive Streams 스펙: https://www.reactive-streams.org/