# 💡 MicroServer 프레임워크

## 🎯 금융 SI 프로젝트를 효율적으로 수행하기 위한 솔루션

금융 SI 프로젝트는 금융사별로 유사한 처리 프로세스와 보안 인증, 솔루션이 사용됩니다.  
이로 인해 **중복 개발이 발생**하고, **업무 외 부가 기능 개발**에 많은 리소스를 소모하게 됩니다.  

**MicroServer**는 이러한 문제를 해결하기 위해 설계된  
**표준화된 개발 프레임워크**입니다.

---

## 📌 주요 목적

- 금융 SI 환경에 최적화된 **로컬/서버 개발 환경 표준화**
- 반복되는 공통 기능을 **재사용 가능한 라이브러리 형태**로 제공
- 개발자가 **업무 로직 개발에만 집중**할 수 있도록 지원
- 전행 표준 인터페이스 연계 지원 (**MCA / EAI / FEP**)

---

## 🛠️ 핵심 기능 구성

| 기능 영역            | 설명                                                                 |
|---------------------|----------------------------------------------------------------------|
| ✅ 표준 개발환경     | 로컬 및 서버 환경에 대한 설정/디렉토리 구조 표준화                  |
| ✅ 공통 기능 라이브러리 | 인증, 에러처리, 로그, API 호출, 메시지 처리 등 반복 기능 제공         |
| ✅ 전문 연계         | MCA / EAI / FEP 전문 레이아웃 및 수·발신 기능 내장                   |

---

## 🧩 구조 개요 (Diagram)

- ✅ **표준 개발환경 제공**
  - 로컬 및 서버 환경 디렉토리/설정 표준화
- ✅ **공통 기능 라이브러리 제공**
  - 인증, 로깅, 에러처리, 공통 API 연동 등 내장
- ✅ **전문 연계 기능 내장**
  - MCA / EAI / FEP 전문 송수신 및 레이아웃 처리




⬇️⬇️⬇️

### 👨‍💻 개발자가 집중할 영역

- 🧩 **업무 로직 개발**
  - UI/UX, 비즈니스 로직 구현 등 핵심 도메인에만 집중 가능


 


## 🏗️ 아키텍처 상세 설명

**MicroServer**는 Spring Boot 기반의 **MSA(Microservice Architecture)** 프레임워크입니다.  
백엔드에서는 효율적인 REST API 생성을 지원하고, 프론트엔드는 **Thymeleaf 템플릿**으로 레이아웃 기반의 화면 개발이 가능합니다.

- 도메인 모듈과 공통 모듈을 분리하여 핵심 기능을 은닉하고
- 라이브러리 형태로 제공함으로써
- 개발자가 **업무 로직에만 집중**할 수 있도록 설계되었습니다.

---

### 📁 프로젝트 구성

**MicroServer**는 Maven 기반의 멀티모듈 구조로 구성되며, 다음과 같은 모듈을 포함합니다:

microserver-module/
├─ module-common.jar
├─ module-relayclient.jar
├─ module-relayserver.jar

microserver-admin/
├─ m-admin.jar

microserver-runtime/
├─ m-runtime.jar


---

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

---

#### 🚀 microserver-runtime 프로젝트

##### m-runtime.jar

- 실제 **비즈니스 업무 기능** 구현 영역

---

## ✅ 기대 효과

- 공통/인프라 코드의 재사용으로 **생산성 향상**
- 표준화된 환경 제공으로 **학습 및 유지보수 용이**
- 개발자가 **핵심 업무 기능 개발에 집중** 가능






&nbsp;   
&nbsp;

> [!NOTE]
> "MicroServer" 는 스프링부트로 만드는 MSA(MicroServiceArchitecture) 기반의 프레임워크 입니다.   
> 백엔드 RestApi를 효율적으로 생성하고, Thymeleaf로 템플릿 레이아웃을 통해 화면을 개발 할 수 있습니다.  
> Domain 모듈과 공통 모듈로 분리개발되어 주요 기능을 은닉하여 라이브러리로 제공하여 업무개발에 집중 할 수 있도록 설계 되었습니다.


&nbsp;
&nbsp;

### 구성   
MicroServer는 스프링부트 maven 멀티모듈 프로젝트 입니다.
아래의 모듈로 구성되어 있습니다.  
<kbd><img width="426" alt="스크린샷 2025-04-04 13 04 35" src="https://github.com/user-attachments/assets/e0f73755-8bfc-4b8f-9fb4-1dc0729b8939" style ="border: 1px solid black;" /></kbd>

&nbsp;
&nbsp;

#### microserver-module프로젝트   
프로젝트에서 공통으로 제공되어야 하는 기능이나 공통으로 설정이 필요한 기능을 제공하는 모듈생성 프로젝트이다.   
jar 로 배포하여 runtime 프로젝트에 라이브러리로 포함한다.
> 1. ***module-common.jar***   
>  - 스프링시큐리티 인증(ID/PW, JWT, oAuth2) 기능 
>  - 공통코드 전체목록 캐싱 기능   
>  - 업무메뉴 전체목록 캐싱 기능   
>  - 전문레이아웃 전체목록 캐싱처리  
>  - 전문 Message Builder 기능
>  - 전문 Message Parser 기능 
>  - id generate 기능
>  - Thymeleaf 템플릿 관리 
>  - logback 로깅 처리.    
>  - 멀티 DaraSource 관리 
>  - 환경설정 민감정보(데이타베이스 암호등.) 암/복호화 기능.      
>  - spring-doc swagger    
>  - Response 응답메시지 포맷.       
>  - Filter 등록기능 : Request Wrapper 로 RequestBody 로깅 필터, MDC 필터등
>  - AOP 인터셉터로 preProcess & postProcess 처리
>  - ExceptionHandler 처리  
>  - BizUtils    
>   &nbsp;
>   &nbsp;
>
> 2. ***module-relayclient.jar***   
> - 전문 Message 송신(클라이언트) 기능   
>   &nbsp;
>   &nbsp;
>    
> 3. ***module-relay server.jar***   
> - NonBlocking 소켓 스트림 중계서비스 생성 기능
> - NonBlocking Object 스트림 중계서비스 생성 기능
   
&nbsp;

#### microserver-amin프로젝트    
> 1. ***m-admin.jar***  
> - 공통코드 관리기능
> - 메뉴관리기능
> - 관리자 관리기능
> - 전문 Message 관리기능
> - 중계서비스 관리기능 
> - 게시판 관리기능

&nbsp;


#### microserver-runtime프로젝트   
> 1. ***m-runtime.jar***  
> - 비지니스 업무기능   



&nbsp;
&nbsp;


### 개발환경
- *JDK 17* <a href="https://adoptium.net/temurin/releases/?os=any&package=jdk&version=11" > ( 다운로드 :: temurin adoptium )</a>
- *Oracle 12c*
- *Spring boot 3.3.6*
- *myBatis 2.3.0*
- *JPA*
- *springdoc-openapi-ui 1.7.0*  

#### Restful API 예시
<img width="500" alt="Screenshot 2025-02-05 at 9 43 54 PM" src="https://github.com/user-attachments/assets/8ded15c6-7c92-4464-96c4-cbfbbec97c70" />


#### Thymeleaf 예시 (부트스트랩)
<img width="800" alt="Screenshot 2025-02-05 at 10 04 02 PM" src="https://github.com/user-attachments/assets/5779b446-52a2-4087-be66-29bc06317f72" />









