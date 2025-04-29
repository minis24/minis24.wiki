# Mono 설명

## 1. Mono란?

- `Mono`는 Reactor 라이브러리에서 제공하는 **Reactive Streams Publisher**의 한 종류입니다.
- **0개 또는 1개**의 데이터를 비동기적으로 제공합니다.
- 주로 "하나의 값" 또는 "값 없음"을 비동기적으로 다루고자 할 때 사용합니다.

---

## 2. DataBuffer란?

- `DataBuffer`는 **바이트 버퍼**(byte buffer)를 추상화한 객체입니다.
- HTTP 요청/응답의 **본문(body)** 내용을 담고 있습니다.
- 즉, HTTP 데이터(예: JSON, 바이너리 파일 등)의 조각(chunk)을 나타냅니다.

---

## 3. Mono<DataBuffer>란?

- `Mono<DataBuffer>`는 "**단일 청크(single chunk)**"의 HTTP 본문 데이터를 비동기적으로 제공하는 Publisher입니다.
- `Flux`가 여러 조각(chunk)을 방출하는 반면, `Mono`는 단 하나의 `DataBuffer`만 발행하거나 아무것도 발행하지 않습니다.

---

## 4. Mono vs Flux

| 구분 | Mono | Flux |
| :--- | :--- | :--- |
| 의미 | 하나의 데이터 조각 또는 없음 | 여러 데이터 조각(스트림) |
| 소비 방식 | 단일 이벤트로 완료 | 여러 번 데이터를 방출하며 완료 |
| 사용 예시 | 소규모 요청 본문, 단일 파일 읽기 | 대용량 스트리밍 요청, 큰 파일 처리 |

---

## 5. 예시 코드

```java
// Mono<DataBuffer> 사용 예제
ServerHttpRequest request = exchange.getRequest();
Mono<DataBuffer> bodyMono = request.getBody().next();

bodyMono.subscribe(dataBuffer -> {
    byte[] bytes = new byte[dataBuffer.readableByteCount()];
    dataBuffer.read(bytes);
    String bodyString = new String(bytes, StandardCharsets.UTF_8);
    System.out.println("Request Body: " + bodyString);
});
```

- `request.getBody()`는 원래 `Flux<DataBuffer>`를 반환합니다.
- `.next()`를 호출하면 Flux에서 첫 번째 `DataBuffer`만 가져와서 Mono로 변환합니다.
- 이렇게 하면 body의 한 조각을 읽을 수 있습니다.

> **주의**:  
> Reactive Streams에서는 데이터를 한 번만 소비할 수 있으니, 로그를 찍을 때는 복제하거나, body를 다시 감싸주는 처리가 필요할 수 있습니다.

---

## 6. 추가 참고

- `Mono<DataBuffer>`를 사용하면 메모리를 아낄 수 있지만, 본문이 여러 조각으로 나눠질 수 있는 경우에는 주의해야 합니다.
- 대용량 파일 업로드, 스트리밍 처리 같은 경우는 `Flux<DataBuffer>`를 그대로 사용해야 합니다.