# 💡 MicroServer 프레임워크

## 🎯 금융 SI 프로젝트를 효율적으로 수행하기 위한 솔루션

금융 SI 프로젝트는 금융사별로 유사한 처리 프로세스와 보안 인증, 솔루션이 사용됩니다.  
이로 인해 **중복 개발이 발생**하고, **업무 외 부가 기능 개발**에 많은 리소스를 소모하게 됩니다.  

**MicroServer**는 이러한 문제를 해결하기 위해 설계된  
**표준화된 개발 프레임워크**입니다.

&nbsp;

---

## 📌 주요 목적

- 금융 SI 환경에 최적화된 **로컬/서버 개발 환경 표준화**
- 반복되는 공통 기능을 **재사용 가능한 라이브러리 형태**로 제공
- 개발자가 **업무 로직 개발에만 집중**할 수 있도록 지원
- 전행 표준 인터페이스 연계 지원 (**MCA / EAI / FEP**)

&nbsp;
---
&nbsp;

## 🛠️ 핵심 기능 구성

| 기능 영역            | 설명                                                                 |
|---------------------|----------------------------------------------------------------------|
| ✅ 표준 개발환경     | 로컬 및 서버 환경에 대한 설정/디렉토리 구조 표준화                  |
| ✅ 공통 기능 라이브러리 | 인증, 에러처리, 로그, API 호출, 메시지 처리 등 반복 기능 제공         |
| ✅ 전문 연계         | MCA / EAI / FEP 전문 레이아웃 및 수·발신 기능 내장                   |

&nbsp;
---
&nbsp;

## 🧩 구조 개요 (Diagram)

- ✅ **표준 개발환경 제공**
  - 로컬 및 서버 환경 디렉토리/설정 표준화
- ✅ **공통 기능 라이브러리 제공**
  - 인증, 로깅, 에러처리, 공통 API 연동 등 내장
- ✅ **전문 연계 기능 내장**
  - MCA / EAI / FEP 전문 송수신 및 레이아웃 처리



&nbsp;
⬇️⬇️⬇️

### 👨‍💻 개발자가 집중할 영역

- 🧩 **업무 로직 개발**
  - UI/UX, 비즈니스 로직 구현 등 핵심 도메인에만 집중 가능

&nbsp;
---
&nbsp;

## ✅ 기대 효과

- 공통/인프라 코드의 재사용으로 **생산성 향상**
- 표준화된 환경 제공으로 **학습 및 유지보수 용이**
- 개발자가 **핵심 업무 기능 개발에 집중** 가능
 
&nbsp;
---
&nbsp;

## 🏗️ 아키텍처 상세 설명

**MicroServer**는 Spring Boot 기반의 **MSA(Microservice Architecture)** 프레임워크입니다.  
백엔드에서는 효율적인 REST API 생성을 지원하고, 프론트엔드는 **Thymeleaf 템플릿**으로 레이아웃 기반의 화면 개발이 가능합니다.

- 도메인 모듈과 공통 모듈을 분리하여 핵심 기능을 은닉하고
- 라이브러리 형태로 제공함으로써
- 개발자가 **업무 로직에만 집중**할 수 있도록 설계되었습니다.

&nbsp;
---
&nbsp;


### 📁 MicroServer 모듈 구성

MicroServer는 Maven 기반의 멀티모듈 구조로 구성되며, 다음과 같은 모듈을 포함합니다:

```
microserver-module/
├── module-common.jar         공통 기능 라이브러리
├── module-relayclient.jar    전문 송신 클라이언트
├── module-relayserver.jar    전문 중계 서버

microserver-admin/
└── m-admin.jar               관리자 기능 (코드/메뉴/사용자 관리 등)

microserver-runtime/
└── m-runtime.jar             비즈니스 업무 처리
```

&nbsp;
---
&nbsp;

### 📦 모듈별 설명

#### ✅ microserver-module 프로젝트

공통 기능 및 설정을 라이브러리(JAR)로 제공

##### module-common.jar

- Spring Security 기반 인증 (ID/PW, JWT, OAuth2)
- 공통 코드 / 업무 메뉴 / 전문 레이아웃 캐싱
- 전문 Message Builder & Parser
- ID Generator
- Thymeleaf 템플릿 관리
- Logback 로깅, Multi DataSource 관리
- 민감정보 암복호화 처리
- SpringDoc Swagger 연동
- 응답 메시지 포맷 정의
- RequestBody / MDC Logging 필터
- AOP 기반 Pre/Post 인터셉터
- 전역 ExceptionHandler
- BizUtils 유틸

##### module-relayclient.jar

- 전문(Message) 송신 클라이언트 기능

##### module-relayserver.jar

- Non-blocking 소켓/객체 스트림 중계 기능

---

#### 🛠 microserver-admin 프로젝트

##### m-admin.jar

- 공통 코드 관리
- 메뉴 관리
- 관리자 계정 관리
- 전문 메시지 관리
- 중계 서비스 관리
- 게시판 관리

&nbsp;
---
&nbsp;

#### 🚀 microserver-runtime 프로젝트

##### m-runtime.jar

- 실제 **비즈니스 업무 기능** 구현 영역




&nbsp;
&nbsp;


---

### ⚙️ 개발 환경

| 항목                    | 버전 / 설명                                  |
|------------------------|-----------------------------------------------|
| ☕ JDK                 | 17 (Temurin - [Adoptium 다운로드](https://adoptium.net/)) |
| 🐬 Database           | Oracle 12c                                     |
| 🌱 Spring Boot        | 3.3.6                                          |
| 🧩 ORM / Mapper        | MyBatis 2.3.0, JPA                             |
| 📘 OpenAPI 문서        | springdoc-openapi-ui 1.7.0                     |
| 🌐 API 통신 방식       | RESTful API                                    |
| 🎨 View Template       | Thymeleaf + Bootstrap                          |

---

### 📸 예시 화면

#### ✅ Restful API 예시  
<img width="500" alt="Screenshot 2025-02-05 at 9 43 54 PM" src="https://github.com/user-attachments/assets/8ded15c6-7c92-4464-96c4-cbfbbec97c70" />

#### ✅ Thymeleaf 화면 예시 (Bootstrap 기반)  
<img width="800" alt="Screenshot 2025-02-05 at 10 04 02 PM" src="https://github.com/user-attachments/assets/5779b446-52a2-4087-be66-29bc06317f72" />








