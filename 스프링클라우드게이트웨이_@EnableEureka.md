# 🛰️ `@EnableEurekaServer` 작동 흐름 및 예제 가이드

Spring Cloud Netflix Eureka는 서비스 등록과 검색을 가능하게 해주는 강력한 툴입니다. `@EnableEurekaServer`는 Spring Boot 애플리케이션을 **Eureka Server**로 만들어줍니다. 이 문서는 해당 애노테이션의 작동 흐름과 예제 코드를 중심으로 상세히 설명합니다.

---

## 🎯 `@EnableEurekaServer`란?

`@EnableEurekaServer`는 Spring Boot 애플리케이션을 Eureka Server로 구동시키는 애노테이션입니다. 이 서버는 Eureka Client들이 자신을 등록하거나 다른 서비스를 검색할 수 있도록 해주는 **서비스 레지스트리** 역할을 합니다.

---

## 🔧 설정 흐름 (Step-by-step)

### 1. Eureka Server 프로젝트 생성

**의존성 추가 (build.gradle 또는 pom.xml)**

```xml
<!-- Spring Cloud Eureka Server -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

### 2. Application 클래스에 애노테이션 추가

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaApplication.class, args);
    }
}
```

### 3. `application.yml` 설정

```yaml
server:
  port: 8761 # Eureka 서버 포트

spring:
  application:
    name: eureka-server

eureka:
  client:
    register-with-eureka: false  # 자기 자신을 다른 서버에 등록하지 않음
    fetch-registry: false        # 다른 Eureka 서버의 레지스트리를 가져오지 않음
```

---

## 🔄 작동 흐름

### 🌐 전체 프로세스 개요

```text
+---------------------+         +---------------------+
|  Eureka Client (A)  | <--->   |   Eureka Server     |
+---------------------+         +---------------------+
                                        ↑
                                        ↓
                               +---------------------+
                               |  Eureka Client (B)  |
                               +---------------------+
```

### 상세 순서

1. Eureka Server 애플리케이션이 실행되면서 내장 Tomcat이 포트 8761에서 실행됨
2. `@EnableEurekaServer`에 의해 Eureka Server 구성 요소들이 자동 구성됨
3. Client A와 Client B가 각각 `@EnableEurekaClient` 또는 `spring-cloud-starter-netflix-eureka-client`를 통해 Eureka Server에 등록됨
4. 각 클라이언트는 **주기적으로 Heartbeat(헬스 체크)** 를 통해 자신이 살아있음을 알림
5. 클라이언트들은 Eureka Server를 통해 다른 서비스의 위치(IP/PORT 등)를 검색할 수 있음
6. Spring Cloud Gateway도 Eureka Client로 등록되어, Eureka로부터 라우팅할 서비스 인스턴스 목록을 동적으로 가져옴

---

## 📦 참고: 클라이언트 예제

```java
@SpringBootApplication
@EnableEurekaClient
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
```

`application.yml` 예:

```yaml
spring:
  application:
    name: user-service

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka
```

---

## 🔗 연계: Spring Cloud Gateway 와의 연동

Spring Cloud Gateway도 Eureka Client로 동작하며, 라우팅 정보(uri: lb://SERVICE-ID)에서 Eureka를 통해 실시간 인스턴스 정보를 확인합니다.

---

## ✅ 요약

| 항목 | 설명 |
|------|------|
| 역할 | 서비스 레지스트리 (서비스 등록 및 검색) |
| 핵심 애노테이션 | `@EnableEurekaServer` |
| 포트 기본값 | 8761 |
| 주요 기능 | 등록, 검색, 상태 확인 (헬스 체크) |
| 연계 가능 | Spring Cloud Gateway, Microservices |

---

> 이 가이드는 마이크로서비스 환경에서 Eureka Server를 구축하고, 연계 시스템들과 어떻게 작동하는지를 명확히 이해하기 위한 문서입니다.
