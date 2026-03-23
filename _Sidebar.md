<!-- GitHub Wiki Menu (Numbered Version - Completed) -->

<h1>1. 개발 가이드</h1>

<details open>
<summary><h3 style="display:inline;">1.1 마이크로서버 개발 가이드</h3></summary>

<h4>로컬개발환경 구축 가이드</h4>
<ul>
<li><a href="./로컬개발환경">로컬개발환경이란?</a></li>
</ul>

<h4>로컬개발환경 세팅 순서</h4>
<ul>
<li><a href="./git포크">Git 포크(Fork) 및 협업 절차</a></li>
<li><a href="./git소스내려받기">MicroServer 소스코드 수신 절차</a></li>
<li><a href="./jvm설치하기">JVM(Adoptium) 설치가이드</a></li>
<li><a href="./STS설치하기">STS 설치 및 설정 가이드</a></li>
<li><a href="./프로젝트import">프로젝트 import 하기</a></li>
<li><a href="./maven설정">Maven 설정 가이드</a></li>
<li><a href="./롬복설정">Lombok 설정 가이드</a></li>
<li><a href="./maven플러그인">Maven 플러그인 설정 가이드</a></li>
</ul>

<h4>vscode 설정 가이드</h4>
<ul>
<li><a href="./vscode 자바개발환경">Maven & Lombok 설정 가이드</a></li>
<li><a href="./vscode설정">Java 프로젝트 실행 설정 가이드</a></li>
<li><a href="./vscode메이븐가이드">Maven 설정 가이드</a></li>
<li><a href="./vscode단축키">커스텀 키 바인딩 설정 가이드</a></li>
<li><a href="./vscodePreviewMode">VSCode Preview Mode</a></li>
</ul>

<h4>프로젝트 기동 준비하기</h4>
<ul>
<li><a href="./VM변수설정">VM변수설정</a></li>
<li><a href="./어플리케이션기동">어플리케이션 기동하기</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">1.2 공통 개발가이드</h3></summary>
<ul>
<li><a href="./스프링시큐리티설정">스프링 시큐리티 설정 가이드</a></li>
<li><a href="./스프링필터가이드">스프링부트 필터 사용 가이드</a></li>
<li><a href="./스프링부트jasypt">설정암호화(Jasypt)</a></li>
<li><a href="./데이터소스설정">DataSource 및 myBatis 설정</a></li>
<li><a href="./예외처리방법">예외처리</a></li>
<li><a href="./swagger가이드">Swagger</a></li>
<li><a href="./타임리프가이드">Thymeleaf</a></li>
<li><a href="./로그백설정">Logback</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">1.3 업무팀 개발가이드</h3></summary>
<ul>
<li><a href="./전문송신">전문 송수신 프로세스</a></li>
<li><a href="./Controller개발가이드">Controller 개발 가이드</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">1.4 어드민 개발가이드</h3></summary>
<ul>
<li><a href="./전문필드순서변경">필드순서 변경</a></li>
<li><a href="./메뉴구조맵">메뉴구조맵</a></li>
</ul>
</details>

<h1>2. 아키텍처 & 기술</h1>

<details open>
<summary><h3 style="display:inline;">2.1 Spring Cloud Gateway</h3></summary>

<h4>스프링 웹플럭스</h4>
<ul>
<li><a href="./spring-webflux-요청흐름">요청 처리 흐름</a></li>
<li><a href="./spring-webflux-httpHandlerToWebHandler">Handler 흐름</a></li>
<li><a href="./spring-webflux-dispatcherHandler">DispatcherHandler</a></li>
</ul>

<h4>API 게이트웨이 구축</h4>
<ul>
<li><a href="./스프링클라우드게이트웨이">Gateway 개요</a></li>
<li><a href="./스프링클라우드게이트웨이_overview">구축 개요</a></li>
<li><a href="./스프링클라우드게이트웨이_버전">BOM 설정</a></li>
<li><a href="./스프링클라우드게이트웨이_유레카서버">Eureka 서버</a></li>
<li><a href="./스프링클라우드게이트웨이_@EnableEureka">EnableEurekaServer</a></li>
<li><a href="./스프링클라우드게이트웨이_라우팅정책">라우팅 정책</a></li>
<li><a href="./스프링클라우드게이트웨이_설정">설정</a></li>
<li><a href="./스프링클라우드게이트웨이_https등록">Eureka 클라이언트 HTTPS 로 등록</a></li>
<li><a href="./스프링클라우드게이트웨이_등록실패시처리">Eureka 클라이언트 등록 실패 문제 해결</a></li>
<li><a href="./스프링클라우드게이트웨이_인증설정">Eureka 클라이언트 인증 추가 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_IpKeyResolver">Gateway - IpKeyResolver 설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_라우팅상세">라우팅 상세설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_리액티브기반설정">Reactive 기반 설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_FLUX">Flux, Reactive Streams Publisher, HTTP Body Chunk</a></li>
<li><a href="./스프링클라우드게이트웨이_MONO">Mono란?</a></li>
<li><a href="./스프링클라우드게이트웨이_웹필터_로깅">Spring Cloud Gateway WebFilter 구현 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_웹필터_MDC">WebFlux 환경에서 Reactor Context 기반 MDC 연동 가이드</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">2.2 모듈 개발</h3></summary>
<ul>
<li><a href="./01_webclient">웹클라이언트 개발</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">2.3 DevOps / 인프라</h3></summary>
<ul>
<li><a href="./gitea설치하기">gitea 설치</a></li>
</ul>
</details>

<h1>3. 프로젝트</h1>

<details open>
<summary><h3 style="display:inline;">3.1 IBK 디지털뱅킹 리빌딩 1단계</h3></summary>

<h4>분석자료</h4>
<ul>
<li><a href="./asis_menutree_ib">개인 i-One뱅크 메뉴구조</a></li>
<li><a href="./k8s_cluster_design_options">클러스터 구성안</a></li>
<li><a href="./k8s_architecture_ai_project">클러스터 구조 설계(1)</a></li>
<li><a href="./k8s_architecture_with_ingress_gateway">클러스터 구조 설계(2)</a></li>
<li><a href="./k8s_ingress_gateway_flow">Ingress-Gateway 호출 흐름(1)</a></li>
<li><a href="./k8s_ingress_gateway_flow_detailed">Ingress-Gateway 호출 흐름(2)</a></li>
<li><a href="./ingress_vs_gateway_full">Ingress vs API Gateway 상세 설명(1)</a></li>
<li><a href="./ingress_gateway_full_with_lb">Ingress vs API Gateway 상세 설명(2)</a></li>
<li><a href="./kubernetes_node_labeling_guide">노드 레이블</a></li>
<li><a href="./internal_integration_architecture">내부연계 API</a></li>
<li><a href="./Service_Architecture_Design">서비스구성</a></li>
<li><a href="./common-business-ui-api-guide">공통 업무 UI + API 설계</a></li>
</ul>

<h4>요건 분석</h4>
<ul>
<li><a href="./IBK_requirements_full_list">기능 요건 목록</a></li>
<li><a href="./ibk_manpower_plan_review">인력투입계획</a></li>
</ul>
</details>

<h1>4. 자료정리</h1>

<details open>
<summary><h3 style="display:inline;">4.1 자료정리</h3></summary>
<ul>
<li><a href="./Auth_Design_v1.0">통합인증구현방안</a></li>
<li><a href="./Auth_Design_v1.1">통합인증구현방안1</a></li>
<li><a href="./Auth_Design_v1.2">통합인증구현방안2</a></li>
<li><a href="./Auth_Design_v1.3">통합인증구현방안3</a></li>
<li><a href="./Auth_Design_v1.4">통합인증구현방안4</a></li>
</ul>
</details>

<h1>5. 기타</h1>

<details open>
<summary><h3 style="display:inline;">5.1 기타</h3></summary>
<ul>
<li><a href="./전주_변산반도">전주 + 변산반도</a></li>
<li><a href="./완도힐링여행">완도 여행</a></li>
<li><a href="./전주_완도">전주 경유 완도</a></li>
</ul>
</details>
