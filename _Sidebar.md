# 📱 MicroServer 개발 가이드 (정리본)

> 기존 목차를 **카테고리/목적 기준으로 재구성** (누락 없음)

---

## 🧱 1. 개발환경 (Getting Started)

### 💻 로컬개발환경
- [💻 로컬개발환경이란?](./로컬개발환경)

### 💾 환경 세팅
- (1) [Git 포크(Fork) 및 협업 절차](./git포크)
- (2) [MicroServer 소스코드 수신 절차](./git소스내려받기)
- (3) [JVM(Adoptium) 설치가이드](./jvm설치하기)
- (4) [STS 설치 및 설정 가이드](./STS설치하기)
- (5) [프로젝트 import 하기](./프로젝트import)
- (6) [Maven 설정 가이드](./maven설정)
- (7) [Lombok 설정 가이드](./롬복설정)
- (8) [Maven 플러그인 설정 가이드](./maven플러그인)

#### (참고) VSCode
- [Maven & Lombok 설정](./vscode 자바개발환경)
- [Java 실행 설정](./vscode설정)
- [Maven 설정](./vscode메이븐가이드)
- [단축키 설정](./vscode단축키)
- [Preview Mode](./vscodePreviewMode)

### 🚀 기동 준비
- (1) [VM 변수 설정](./VM변수설정)
- (2) [어플리케이션 기동](./어플리케이션기동)

---

## 🧑‍💻 2. 공통 개발 가이드

- [스프링 시큐리티](./스프링시큐리티설정)
- [필터 가이드](./스프링필터가이드)
- [Jasypt 설정암호화](./스프링부트jasypt)
- [DataSource / MyBatis](./데이터소스설정)
- [예외처리](./예외처리방법)
- [Swagger](./swagger가이드)
- [Thymeleaf](./타임리프가이드)
- [Logback](./로그백설정)

---

## 🏗️ 3. 애플리케이션 개발

### 업무 개발
- [전문 송수신 프로세스](./전문송신)
- [Controller 개발 가이드](./Controller개발가이드)

### 어드민 개발
- [필드 순서 변경](./전문필드순서변경)
- [메뉴 구조 맵](./메뉴구조맵)

---

## 🌐 4. API Gateway & Reactive

### WebFlux
- [요청 흐름](./spring-webflux-요청흐름)
- [HttpHandler → WebHandler](./spring-webflux-httpHandlerToWebHandler)
- [DispatcherHandler](./spring-webflux-dispatcherHandler)

### Spring Cloud Gateway
- [개요](./스프링클라우드게이트웨이)
- [구축 개요](./스프링클라우드게이트웨이_overview)
- [BOM 설정](./스프링클라우드게이트웨이_버전)
- [Eureka 서버](./스프링클라우드게이트웨이_유레카서버)
- [@EnableEureka](./스프링클라우드게이트웨이_@EnableEureka)
- [라우팅 정책](./스프링클라우드게이트웨이_라우팅정책)
- [설정](./스프링클라우드게이트웨이_설정)
- [HTTPS 등록](./스프링클라우드게이트웨이_https등록)
- [등록 실패 처리](./스프링클라우드게이트웨이_등록실패시처리)
- [인증 설정](./스프링클라우드게이트웨이_인증설정)
- [IpKeyResolver](./스프링클라우드게이트웨이_IpKeyResolver)
- [라우팅 상세](./스프링클라우드게이트웨이_라우팅상세)
- [Reactive 설정](./스프링클라우드게이트웨이_리액티브기반설정)
- [Flux](./스프링클라우드게이트웨이_FLUX)
- [Mono](./스프링클라우드게이트웨이_MONO)
- [WebFilter 로깅](./스프링클라우드게이트웨이_웹필터_로깅)
- [MDC 연동](./스프링클라우드게이트웨이_웹필터_MDC)

---

## ⚙️ 5. DevOps

- [Gitea 설치](./gitea설치하기)

---

## 🧩 6. 모듈 개발
- [WebClient](./01_webclient)

---

## ☸️ 7. 인프라 / Kubernetes 설계

- [클러스터 단일/분리](./k8s_cluster_design_options)
- [클러스터 구조(1)](./k8s_architecture_ai_project)
- [클러스터 구조(2)](./k8s_architecture_with_ingress_gateway)
- [Ingress 흐름(1)](./k8s_ingress_gateway_flow)
- [Ingress 흐름(2)](./k8s_ingress_gateway_flow_detailed)
- [Ingress vs Gateway(1)](./ingress_vs_gateway_full)
- [Ingress vs Gateway(2)](./ingress_gateway_full_with_lb)
- [노드 레이블](./kubernetes_node_labeling_guide)

---

## 🏛️ 8. 아키텍처 설계

- [내부연계 API](./internal_integration_architecture)
- [서비스 구성](./Service_Architecture_Design)
- [공통 UI/API](./common-business-ui-api-guide)

---

## 📊 9. 프로젝트 (IBK)

### 분석
- [메뉴 구조](./asis_menutree_ib)

### 요건
- [기능 요건](./IBK_requirements_full_list)
- [인력 계획](./ibk_manpower_plan_review)

---

## 📚 10. 인증 / 기술 정리

- [Auth v1.0](./Auth_Design_v1.0)
- [Auth v1.1](./Auth_Design_v1.1)
- [Auth v1.2](./Auth_Design_v1.2)
- [Auth v1.3](./Auth_Design_v1.3)
- [Auth v1.4](./Auth_Design_v1.4)

---

## 🧳 11. 기타

- [전주+변산반도](./전주_변산반도)
- [완도 힐링 여행](./완도힐링여행)
- [전주 경유 완도](./전주_완도)

---

> 기존 모든 항목 유지 + 구조만 재정렬
