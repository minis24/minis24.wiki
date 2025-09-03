# 마이크로서버 프로젝트 백엔드 개발 가이드

## 1. REST API 컨트롤러 개발 절차

마이크로서버 프로젝트에서 REST API를 개발할 때 다음과 같은 절차로 컨트롤러를 구현합니다.

### 1.1 기본 컨트롤러 구조

```java
@Slf4j
@RestController
@Tag(name = "01.전문관리", description = "전문 관리 API 콘트롤러")
@RequestMapping("/api/domain/msg")
public class YourController {
    
    private final YourService service;
    
    public YourController(YourService service) {
        this.service = service;
    }
    
    // API 메서드들 구현
}
```

### 1.2 주요 어노테이션

- `@RestController`: JSON 응답을 반환하는 REST API용 컨트롤러
- `@Tag`: Swagger 문서화를 위한 태그 정보
- `@RequestMapping`: 기본 URL 패턴 지정
- `@Slf4j`: 로깅 유틸리티 제공

## 2. REST API 메서드 구현

### 2.1 GET 메서드 구현

```java
@Tag(name = "01.전문관리")
@Operation(summary = "01.전체 전문 트리 데이터 조회", description = "전체 전문의 트리데이터 조회 API")
@GetMapping(value = "/tree", produces = "application/json; charset=utf-8")
public ResponseEntity<CommonResponseBodyLayout<?,?>> getTree(
        @ParameterObject
        @ModelAttribute @Valid RequestDto req
) throws Exception {
    
    log.info("요청 정보 로깅: {}", req);
    
    // 서비스 호출
    Map<String, Object> paramData = Map.of();
    ResponseDto result = service.getDataFromService(paramData);
    
    // 응답 생성
    CommonResponseContentsDto.ResHeader resHeader = new CommonResponseContentsDto.ResHeader();
    resHeader.setRsCd("0000");
    resHeader.setRsMsg("정상처리되었습니다.");
    
    CommonResponseBodyLayout<?,?> responseBodyLayout = 
            CommonResponseBodyLayout.builder()
                    .dataBody(result)
                    .dataHeader(resHeader)
                    .build();
    
    return new ResponseEntity<>(responseBodyLayout, HttpStatus.OK);
}
```

### 2.2 POST 메서드 구현

```java
@Tag(name = "01.전문관리")
@Operation(summary = "전문 데이터 저장", description = "새로운 전문 데이터를 저장하는 API")
@PostMapping(value = "/save", produces = "application/json; charset=utf-8")
public ResponseEntity<CommonResponseBodyLayout<?,?>> saveData(
        @RequestBody @Valid RequestDto req
) throws Exception {
    
    log.info("POST 요청 정보 로깅: {}", req);
    
    // 서비스 호출
    ResponseDto result = service.saveData(req);
    
    // 응답 생성
    CommonResponseContentsDto.ResHeader resHeader = new CommonResponseContentsDto.ResHeader();
    resHeader.setRsCd("0000");
    resHeader.setRsMsg("정상처리되었습니다.");
    
    CommonResponseBodyLayout<?,?> responseBodyLayout = 
            CommonResponseBodyLayout.builder()
                    .dataBody(result)
                    .dataHeader(resHeader)
                    .build();
    
    return new ResponseEntity<>(responseBodyLayout, HttpStatus.CREATED);
}
```

### 2.3 응답객체(ResponseEntity) 생성 절차

마이크로서버 프로젝트에서는 응답 형식을 일관되게 유지하기 위해 `CommonResponseBodyLayout` 클래스를 사용합니다:

1. **응답 헤더 생성**
   ```java
   CommonResponseContentsDto.ResHeader resHeader = new CommonResponseContentsDto.ResHeader();
   resHeader.setRsCd("0000"); // 성공 코드
   resHeader.setRsMsg("정상처리되었습니다.");
   ```

2. **응답 Body 구성**
   ```java
   CommonResponseBodyLayout<?,?> responseBodyLayout = 
           CommonResponseBodyLayout.builder()
                   .dataBody(result) // 비즈니스 데이터
                   .dataHeader(resHeader) // 응답 헤더
                   .build();
   ```

3. **ResponseEntity 생성**
   ```java
   ResponseEntity<CommonResponseBodyLayout<?,?>> responseEntity = 
           new ResponseEntity<>(responseBodyLayout, HttpStatus.OK);
   ```

## 3. 요청 파라미터 매핑

### 3.1 VO 클래스 설계

마이크로서버 프로젝트에서는 요청 및 응답용 VO를 다음과 같이 구성합니다:

```java
@Schema(description = "서비스 태스크 목록을 요청/응답 하는 Vo")
@Data
public class RqstMessageList {
    
    @ParameterObject
    @JsonAutoDetect
    @Data
    @NoArgsConstructor
    @Schema(description = "서비스 태스크 목록을 요청 정보")
    public static class Req {    
        
        @Schema(hidden=false, description = "전문의 업무구분 코드")
        private String bizCode;
        
        @Schema(hidden=false, description = "전문의 업무상세구분 코드")
        private String bizDtlCode;
    }
    
    @JsonAutoDetect
    @Data
    @Builder
    @NoArgsConstructor
    @AllArgsConstructor
    public static class Res implements Serializable {
        private static final long serialVersionUID = -652341521744954343L;
        
        @Schema(hidden=false, description = "전문 식별자")
        @JsonProperty("msgId")
        private String msgId;
        
        // 기타 응답 필드들...
    }
}
```

### 3.2 요청 파라미터 매핑 절차

1. **쿼리 파라미터 매핑 (`@ModelAttribute`)**
   
   `GET` 요청의 쿼리 파라미터를 VO에 매핑할 때:
   ```java
   @GetMapping("/list")
   public ResponseEntity<?> list(
           @ParameterObject
           @ModelAttribute @Valid RqstMessageList.Req req
   ) {
       // bizCode, bizDtlCode 등이 요청 파라미터로부터 자동 매핑됨
   }
   ```
   
   - URL 예시: `/api/domain/msg/list?bizCode=BIZ&bizDtlCode=001`
   - 자동으로 `req.bizCode = "BIZ"`, `req.bizDtlCode = "001"`로 매핑됨

2. **JSON 바디 매핑 (`@RequestBody`)**
   
   `POST`, `PUT` 요청의 JSON 바디를 VO에 매핑할 때:
   ```java
   @PostMapping("/save")
   public ResponseEntity<?> save(
           @RequestBody @Valid RqstMessageList.Req req
   ) {
       // JSON 바디에서 bizCode, bizDtlCode 등이 자동 매핑됨
   }
   ```
   
   - JSON 바디 예시: `{"bizCode": "BIZ", "bizDtlCode": "001"}`
   - 자동으로 `req.bizCode = "BIZ"`, `req.bizDtlCode = "001"`로 매핑됨

## 4. Swagger 문서화

### 4.1 API 문서화 어노테이션

마이크로서버 프로젝트에서는 Swagger 3(OpenAPI)를 사용하여 API 문서화를 지원합니다:

```java
@Tag(name = "01.전문관리", description = "전문 관리 API 콘트롤러")
@Operation(summary = "01.전체 전문 트리 데이터 조회", description = "전체 전문의 트리데이터 조회 API")
@GetMapping(value = "/tree", produces = "application/json; charset=utf-8")
```

### 4.2 VO 문서화 어노테이션

VO 클래스의 필드들은 다음과 같이 문서화합니다:

```java
@Schema(description = "서비스 태스크 목록을 요청 정보")
public static class Req {
    
    @Schema(hidden=false, description = "전문의 업무구분 코드")
    private String bizCode;
}
```

### 4.3 파라미터 문서화

API 파라미터 정보를 문서화할 때는 `@ParameterObject` 어노테이션을 사용합니다:

```java
@GetMapping("/list")
public ResponseEntity<?> list(
        @ParameterObject
        @ModelAttribute @Valid RqstMessageList.Req req
) {
    // ...
}
```

## 5. 요청 검증 및 데이터 바인딩

### 5.1 @RequestBody

- **용도**: JSON 또는 XML 형식의 요청 본문을 Java 객체로 변환
- **특징**: 
  - HTTP 요청 본문을 VO 객체로 매핑
  - POST, PUT 요청에서 주로 사용
  - Content-Type이 application/json인 경우 적합

```java
@PostMapping("/save")
public ResponseEntity<?> save(
        @RequestBody @Valid RqstMessageList.Req req
) {
    // req 객체에 JSON 바디 내용이 매핑됨
}
```

### 5.2 @ModelAttribute

- **용도**: 쿼리 파라미터 또는 폼 데이터를 Java 객체로 변환
- **특징**:
  - URL 쿼리 파라미터를 VO 객체에 매핑
  - GET 요청에서 주로 사용
  - 파라미터명이 객체의 프로퍼티명과 일치해야 함

```java
@GetMapping("/list")
public ResponseEntity<?> list(
        @ModelAttribute @Valid RqstMessageList.Req req
) {
    // req.bizCode, req.bizDtlCode에 쿼리 파라미터가 매핑됨
}
```

### 5.3 @Valid

- **용도**: 요청 객체의 유효성 검증
- **특징**:
  - Bean Validation API 기반 검증 수행
  - 검증 실패 시 MethodArgumentNotValidException 발생
  - 컨트롤러 호출 전에 검증 수행

```java
@Data
public static class Req {
    @NotBlank(message = "업무코드는 필수 입력값입니다")
    @Size(max = 10, message = "업무코드는 10자 이내로 입력해주세요")
    private String bizCode;
    
    // ...
}

@GetMapping("/list")
public ResponseEntity<?> list(
        @ModelAttribute @Valid RqstMessageList.Req req
) {
    // 검증을 통과한 경우만 실행됨
}
```

### 5.4 검증 예외 처리

유효성 검증 실패 시 예외 처리를 위한 글로벌 예외 핸들러를 구현합니다:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<CommonResponseBodyLayout<?,?>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        
        List<String> errors = ex.getBindingResult()
                .getAllErrors()
                .stream()
                .map(DefaultMessageSourceResolvable::getDefaultMessage)
                .collect(Collectors.toList());
        
        CommonResponseContentsDto.ResHeader resHeader = new CommonResponseContentsDto.ResHeader();
        resHeader.setRsCd("9999");
        resHeader.setRsMsg("입력값 검증 오류가 발생했습니다.");
        
        CommonResponseBodyLayout<?,?> responseBodyLayout = 
                CommonResponseBodyLayout.builder()
                        .dataBody(errors)
                        .dataHeader(resHeader)
                        .build();
        
        return new ResponseEntity<>(responseBodyLayout, HttpStatus.BAD_REQUEST);
    }
}
```

## 결론

마이크로서버 프로젝트에서 REST API 개발 시에는 표준 응답 형식을 준수하고, 적절한 문서화와 검증을 통해 안정적인 API를 제공해야 합니다. 이 가이드를 참고하여 일관된 방식으로 API를 개발하면 유지보수성과 확장성이 뛰어난 시스템을 구축할 수 있습니다.