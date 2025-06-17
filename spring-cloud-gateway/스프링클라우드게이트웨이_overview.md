# 1장. 클라우드 게이트웨이 구축 개요

## 1.1 프로젝트 개요
Spring Boot 3.4.1 버전과 최신 Spring Cloud BOM을 기반으로, 마이크로서비스 아키텍처(MSA) 환경에서 **Spring Cloud Gateway**를 설치하고 설정하는 방법을 다룬다. 이를 통해 외부 요청을 내부 서비스로 안정적이고 유연하게 라우팅하는 시스템을 구축한다.

## 1.2 사용 기술 스택
| 항목 | 버전 |
|:----|:----|
| Spring Boot | 3.4.1 |
| Spring Cloud BOM | 2023.0.2 (Kilburn SR2) |
| Eureka Server | Netflix Eureka |
| Spring Cloud Gateway | Spring Cloud Gateway |

> **참고**: Spring Cloud 2023.0.2 버전은 Spring Boot 3.4.x 버전과 호환된다.

## 1.3 구축 흐름
1. **Eureka Server 준비 및 연결**
   - 서비스 등록 및 검색 기능 제공
2. **Spring Cloud Gateway 설치 및 설정**
   - API 요청 라우팅
   - 필터 및 라우팅 정책 설정
3. **고급 설정 적용**
   - HTTPS 인증서 적용
   - Rate Limiting(속도 제한)
   - IP Key Resolver 적용

- **Eureka Server**는 반드시 **`spring.servlet.type=SERVLET`** 방식으로 설정합니다.
- **Gateway Server**는 반드시 **`spring.main.web-application-type=REACTIVE`** 방식으로 설정합니다.
- 이 설정은 **서비스 등록 및 라우팅 정상 동작**을 위해 필수입니다.


## 1.4 주요 설정 요약
- **Maven BOM 설정**
  ```xml
  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>2023.0.2</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
  ```

- **Eureka Client 설정**
  ```xml
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
  </dependency>
  ```

- **Gateway Starter 설정**
  ```xml
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
  </dependency>
  ```

- **Eureka Server URL 예시**
  ```properties
  eureka.client.service-url.defaultZone=http://localhost:8761/eureka
  ```

- **기본 Route 설정 예시**
  ```yaml
  spring:
    cloud:
      gateway:
        routes:
          - id: example-service
            uri: lb://EXAMPLE-SERVICE
            predicates:
              - Path=/example/**
  ```


- **Eureka Server (SERVLET 기반) 예시**
   ```yaml
   spring:
     application:
       name: eureka-server
    main:
       web-application-type: servlet
   ```



- **Gateway Server (REACTIVE 기반) 예시**
   ```yaml
   spring:
     application:
       name: gateway-server
     main:
       web-application-type: reactive
   ```


---

## 문서 구성 예고
- **2장. Eureka 등록 및 설정**
- **3장. Gateway 설치 및 설정**
