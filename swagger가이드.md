# Swagger 개발 가이드

## 개요
이 가이드는 마이크로서버 프로젝트에서 사용하는 Swagger(SpringDoc OpenAPI) 설정 및 사용 방법에 대한 문서입니다.

## Swagger란?
Swagger는 RESTful API를 설계, 구축, 문서화, 사용하는 데 도움이 되는 OpenAPI 명세를 기반으로 한 도구입니다. 본 프로젝트에서는 SpringDoc을 통해 Swagger UI를 구현하여 API 문서를 자동화하고 있습니다.

## 접속 방법
Swagger UI는 다음 URL을 통해 접근할 수 있습니다:
```
http://127.0.0.1:8091/swagger-ui/index.html
```

## 설정 구조
프로젝트에서는 `SwaggerConfig.java` 파일을 통해 Swagger 설정을 관리합니다. 이 설정은 다음과 같은 주요 기능을 제공합니다:

1. API 그룹화 (GroupedOpenApi)
2. 프로젝트 정보 설정 (OpenAPI)
3. 인증 스키마 설정 (SecurityScheme)

## 주요 설정 요소

### 프로젝트 기본 정보
프로젝트 정보는 application properties에서 다음 속성을 통해 관리됩니다:

```properties
springdoc.project.version=       # 프로젝트 버전
springdoc.project.name=          # 프로젝트 이름
springdoc.project.desc=          # 프로젝트 설명
springdoc.project.license.name=  # 라이센스 이름
springdoc.project.license.url=   # 라이센스 URL
springdoc.project.committer.name=# 개발자 이름
springdoc.project.committer.email=# 개발자 이메일
springdoc.project.committer.site=# 개발자 사이트
springdoc.project.term-of-service=# 서비스 약관
```

### 인증 설정
인증 관련 설정은 다음 속성으로 관리됩니다:

```properties
springdoc.auth.scheme.name=      # 인증 스키마 이름 (ex: bearer)
springdoc.auth.scheme.format=    # 인증 포맷 (ex: JWT)
springdoc.auth.scheme.text=      # 인증 스키마 텍스트
```

## API 그룹화
프로젝트에서는 API를 다음과 같이 그룹화하여 관리하고 있습니다:

1. 전체 API (`01.전체 API`) - 모든 API 포함
2. 전문관리 (`02.전문관리`) - `/adm/msg/**` 경로
3. 코드관리 (`03.코드관리`) - `/adm/code/**` 경로
4. 메뉴관리 (`04.메뉴관리`) - `/adm/mnu/**` 경로
5. 송수신테스트 (`05.송수신테스트`) - `/api/tran/**` 경로

## 코드 예시

### Swagger 설정 클래스

```java
@Slf4j
@Configuration
public class SwaggerConfig {
    // 프로젝트 기본정보 프로퍼티
    @Value("${springdoc.project.version}")
    public String projectVersion;
    
    // ... 기타 프로퍼티 ...
    
    @Bean
    public GroupedOpenApi totalApi() {
        return GroupedOpenApi.builder()
                .group("01.전체 API").pathsToMatch("/**").build();
    }
    
    // ... 기타 API 그룹 ...
    
    @Bean
    public OpenAPI openAPI() {
        Info info = new Info()
                .title(this.projectName)
                .version(this.projectVersion)
                // ... 기타 정보 설정 ...
                
        // 인증 설정
        SecurityRequirement securityRequirement = new SecurityRequirement()
                                                    .addList(this.schemeText);
        
        Components components = new Components()
                .addSecuritySchemes(this.schemeText, 
                            new SecurityScheme()
                                .name(this.schemeText)
                                .type(SecurityScheme.Type.HTTP)
                                .scheme(this.schemeName)
                                .bearerFormat(this.schemeFormat));
        
        return new OpenAPI().info(info).addSecurityItem(securityRequirement).components(components);
    }
}
```

## API 문서화 방법

### 컨트롤러 레벨 어노테이션
컨트롤러에 대한 전반적인 설명을 제공합니다:

```java
@Tag(name = "코드 관리", description = "코드 관리 API")
@RestController
@RequestMapping("/adm/code")
public class CodeController {
    // ...
}
```

### 메서드 레벨 어노테이션
각 API 엔드포인트에 대한 상세 설명:

```java
@Operation(summary = "코드 목록 조회", description = "코드 목록을 조회합니다.")
@ApiResponses({
    @ApiResponse(responseCode = "200", description = "조회 성공"),
    @ApiResponse(responseCode = "400", description = "잘못된 요청"),
    @ApiResponse(responseCode = "500", description = "서버 오류")
})
@GetMapping("/list")
public ResponseEntity<List<CodeDto>> getCodeList() {
    // ...
}
```

### 모델 문서화
DTO나 요청/응답 객체에 대한 설명:

```java
public class CodeDto {
    @Schema(description = "코드 ID", example = "CODE001")
    private String codeId;
    
    @Schema(description = "코드명", example = "시스템 코드")
    private String codeName;
    
    // ...
}
```

## 활용 팁

1. **응답 모델 정의**: API 응답 구조를 명확히 정의하여 문서화합니다.
2. **필수 파라미터 표시**: 필수 파라미터는 `@Parameter(required = true)`로 표시합니다.
3. **예제 값 제공**: `example` 속성을 활용하여 예제 값을 제공합니다.
4. **그룹화 활용**: 관련 API를 적절히 그룹화하여 문서 탐색성을 높입니다.

## 의존성 설정

Maven pom.xml에 다음 의존성을 추가해야 합니다:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-ui</artifactId>
    <version>1.6.9</version>
</dependency>
```

## 주의사항

1. 민감한 정보는 API 문서에 노출되지 않도록 주의하세요.
2. 모든 API에 적절한 설명과 응답 코드를 명시하세요.
3. API 그룹 이름은 논리적인 순서를 가질 수 있도록 번호를 포함하는 것이 좋습니다.