<!-- GitHub Wiki Menu (Hierarchical Numbering Complete) -->

<h1>1. 개발 가이드</h1>

<details open>
<summary><h3 style="display:inline;">1.1 마이크로서버 개발 가이드</h3></summary>

<details open>
<summary><h4 style="display:inline;">1.1.1 로컬개발환경 구축 가이드</h4></summary>
<ul>
<li><a href="./로컬개발환경">1.1.1.1 로컬개발환경이란?</a></li>
</ul>
</details>

<details open>
<summary><h4 style="display:inline;">1.1.2 로컬개발환경 세팅 순서</h4></summary>
<ul>
<li><a href="./git포크">1.1.2.1 Git 포크(Fork) 및 협업 절차</a></li>
<li><a href="./git소스내려받기">1.1.2.2 MicroServer 소스코드 수신 절차</a></li>
<li><a href="./jvm설치하기">1.1.2.3 JVM(Adoptium) 설치가이드</a></li>
<li><a href="./STS설치하기">1.1.2.4 STS 설치 및 설정 가이드</a></li>
<li><a href="./프로젝트import">1.1.2.5 프로젝트 import 하기</a></li>
<li><a href="./maven설정">1.1.2.6 Maven 설정 가이드</a></li>
<li><a href="./롬복설정">1.1.2.7 Lombok 설정 가이드</a></li>
<li><a href="./maven플러그인">1.1.2.8 Maven 플러그인 설정 가이드</a></li>
<li><a href="./windows-docker-oracle-local-guide">1.1.2.9 오라클 DB 설치 가이드 </a></li>
<li><a href="./oracle-local-tablespace-user-guide">1.1.2.10 오라클 로컬DB 테이블스페이스 및 사용자 생성 </a></li>
<li><a href="./oracle_table_insert_scripts">1.1.2.11 오라클 로컬DB 테이블 생성 스크립트 </a></li>
<li><a href="./oracle-bbs-table-ddl-guide">1.1.2.12 오라클 로컬DB 게시판 관리 스크립트 </a></li>
<li><a href="./oracle-user-table-ddl-guide">1.1.2.13 오라클 로컬DB 사용자 관리 스크립트 </a></li>
</ul>
</details>

<details open>
<summary><h4 style="display:inline;">1.1.3 (참고) vscode 설정 가이드</h4></summary>
<ul>
<li><a href="./vscode 자바개발환경">1.1.3.1 Maven &amp; Lombok 설정 가이드</a></li>
<li><a href="./vscode설정">1.1.3.2 Java 프로젝트 실행 설정 가이드</a></li>
<li><a href="./vscode메이븐가이드">1.1.3.3 Maven 설정 가이드</a></li>
<li><a href="./vscode단축키">1.1.3.4 커스텀 키 바인딩 설정 가이드</a></li>
<li><a href="./vscodePreviewMode">1.1.3.5 VSCode Preview Mode</a></li>
</ul>
</details>

<details open>
<summary><h4 style="display:inline;">1.1.4 프로젝트 기동 준비하기</h4></summary>
<ul>
<li><a href="./VM변수설정">1.1.4.1 VM변수설정(실행기 정보)</a></li>
<li><a href="./어플리케이션기동">1.1.4.2 어플리케이션 기동하기</a></li>
</ul>
</details>
</details>

<details open>
<summary><h3 style="display:inline;">1.2 공통 개발가이드</h3></summary>
<ul>
<li><a href="./스프링시큐리티설정">1.2.1 스프링 시큐리티 설정 가이드</a></li>
<li><a href="./스프링필터가이드">1.2.2 스프링부트 필터 사용 가이드</a></li>
<li><a href="./스프링부트jasypt">1.2.3 스프링부트 설정암호화(Jasypt) 가이드</a></li>
<li><a href="./데이터소스설정">1.2.4 DataSource 및 myBatis 설정 가이드</a></li>
<li><a href="./예외처리방법">1.2.5 예외처리(Exception Handling) 가이드</a></li>
<li><a href="./swagger가이드">1.2.6 Swagger 설정 및 사용 가이드</a></li>
<li><a href="./타임리프가이드">1.2.7 Thymeleafe 설정 및 개발 가이드</a></li>
<li><a href="./로그백설정">1.2.8 Logback 설정 가이드</a></li>
</ul>
</details>

<details open>
<summary><h3 style="display:inline;">1.3 업무팀 개발가이드</h3></summary>
<ul>
<li><a href="./전문송신">1.3.1 MicroServer 전문 송수신 프로세스</a></li>
<li><a href="./Controller개발가이드">1.3.2 백엔드 API Controller 개발 가이드</a></li>
</ul>
</details>

<details open>
<summary><h3 style="display:inline;">1.4 어드민 개발가이드</h3></summary>
<ul>
<li><a href="./전문필드순서변경">1.4.1 전문의 필드순서 변경프로세스</a></li>
<li><a href="./메뉴구조맵">1.4.2 메뉴구조맵 개발 가이드</a></li>
</ul>
</details>

<h1>2. 아키텍처 &amp; 기술</h1>

<details open>
<summary><h3 style="display:inline;">2.1 DevOps / 인프라</h3></summary>
<ul>
<li><a href="./gitea설치하기">2.1.1 깃(gitea) 설치가이드</a></li>
</ul>
</details>

<details open>
<summary><h3 style="display:inline;">2.2 Spring Cloud Gateway</h3></summary>

<details open>
<summary><h4 style="display:inline;">2.2.1 스프링 웹플럭스</h4></summary>
<ul>
<li><a href="./spring-webflux-요청흐름">2.2.1.1 Spring WebFlux의 요청 처리 흐름</a></li>
<li><a href="./spring-webflux-httpHandlerToWebHandler">2.2.1.2 HttpHandler에서 WebHandler 흐름 가이드</a></li>
<li><a href="./spring-webflux-dispatcherHandler">2.2.1.3 DispatcherHandler</a></li>
</ul>
</details>

<details open>
<summary><h4 style="display:inline;">2.2.2 API 게이트웨이 구축</h4></summary>
<ul>
<li><a href="./스프링클라우드게이트웨이">2.2.2.1 Spring Cloud Gateway란?</a></li>
<li><a href="./스프링클라우드게이트웨이_overview">2.2.2.2 Spring Cloud Gateway 구축 개요</a></li>
<li><a href="./스프링클라우드게이트웨이_버전">2.2.2.3 Spring Cloud BOM 설정</a></li>
<li><a href="./스프링클라우드게이트웨이_유레카서버">2.2.2.4 Eureka 서버 설치 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_@EnableEureka">2.2.2.5 @EnableEurekaServer 동작 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_라우팅정책">2.2.2.6 Spring Cloud Gateway 구성 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_설정">2.2.2.7 Spring Cloud Gateway 설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_https등록">2.2.2.8 Eureka 클라이언트 HTTPS 로 등록</a></li>
<li><a href="./스프링클라우드게이트웨이_등록실패시처리">2.2.2.9 Eureka 클라이언트 등록 실패 문제 해결</a></li>
<li><a href="./스프링클라우드게이트웨이_인증설정">2.2.2.10 Eureka 클라이언트 인증 추가 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_IpKeyResolver">2.2.2.11 Gateway - IpKeyResolver 설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_라우팅상세">2.2.2.12 라우팅 상세설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_리액티브기반설정">2.2.2.13 Reactive 기반 설정 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_FLUX">2.2.2.14 Flux, Reactive Streams Publisher, HTTP Body Chunk</a></li>
<li><a href="./스프링클라우드게이트웨이_MONO">2.2.2.15 Mono란?</a></li>
<li><a href="./스프링클라우드게이트웨이_웹필터_로깅">2.2.2.16 Spring Cloud Gateway WebFilter 구현 가이드</a></li>
<li><a href="./스프링클라우드게이트웨이_웹필터_MDC">2.2.2.17 WebFlux 환경에서 Reactor Context 기반 MDC 연동 가이드</a></li>
</ul>
</details>
</details>


<details open>
<summary><h3 style="display:inline;">2.3 인증 / 보안 아키텍처</h3></summary>
<ul>
<li><a href="./pki_pkcs_summary2">2.3.1 전자서명 및 인증서 구조 (PKCS & X.509)</a></li>
<li><a href="./signature-identity-process">2.3.2 전자서명 본인확인 프로세스</a></li>
<li><a href="./corp-cert-issuance">2.3.3 기업뱅킹_비대면_인증서_발급_정리</a></li>
</ul>
</details>


<details open>
<summary><h3 style="display:inline;">2.4 모듈 개발</h3></summary>
<ul>
<li><a href="./01_webclient">2.3.1 웹클라이언트 개발 가이드</a></li>
</ul>
</details>




<h1>3. 프로젝트</h1>

<details close>
<summary><h3 style="display:inline;">3.1 IBK 디지털뱅킹 리빌딩 1단계</h3></summary>
<ul>
<li><a href="./asis_menutree_ib">3.1.1.1 개인 i-One뱅크 앱 메뉴구조</a></li>
<li><a href="./k8s_cluster_design_options">3.1.1.2 클러스터 단일/분리(안)</a></li>
<li><a href="./k8s_architecture_ai_project">3.1.1.3 클러스터 구조 설계(1)</a></li>
<li><a href="./k8s_architecture_with_ingress_gateway">3.1.1.4 클러스터 구조 설계(2)</a></li>
<li><a href="./k8s_ingress_gateway_flow">3.1.1.5 Ingress-Gateway 호출 흐름(1)</a></li>
<li><a href="./k8s_ingress_gateway_flow_detailed">3.1.1.6 Ingress-Gateway 호출 흐름(2)</a></li>
<li><a href="./ingress_vs_gateway_full">3.1.1.7 Ingress vs API Gateway 상세 설명(1)</a></li>
<li><a href="./ingress_gateway_full_with_lb">3.1.1.8 Ingress vs API Gateway 상세 설명(2)</a></li>
<li><a href="./kubernetes_node_labeling_guide">3.1.1.9 노드 레이블</a></li>
<li><a href="./internal_integration_architecture">3.1.1.10 내부연계API 및 SDK 구성</a></li>
<li><a href="./Service_Architecture_Design">3.1.1.11 서비스구성(안)</a></li>
<li><a href="./common-business-ui-api-guide">3.1.1.12 공통 업무 UI + API 설계</a></li>
<li><a href="./push_service_common_platform">3.1.1.13 푸시 서비스를 공통플랫폼으로 표준화</a></li>
<li><a href="./banking_notification_usecases">3.1.1.14 통지/알림 대상 업무</a></li>
<li><a href="./dp_global-app_strategy">3.1.1.15 디지털플랫폼_글로벌뱅크앱_전략</a></li>
<li><a href="./global_banking_ai_multilingual_test_strategy">3.1.1.16 글로벌뱅킹앱 다국어 검증 개요</a></li>
<li><a href="./preliminary_qa_technical_questions">3.1.1.17 사전질의/답변</a></li>
<li><a href="./bank-aiops-data-ingestion-guide">3.1.1.18 은행시스템별 데이터 수집솔루션</a></li>
<li><a href="./kosaf_api_hub_consulting">3.1.1.19 API 허브(API Hub) 구축 및 대외기관 연계 고려사항</a></li>
<li><a href="./ai_data_platform_local_llm_study_plan">3.1.1.20 AI Data Platform & Local LLM Study Roadmap</a></li>
<li><a href="./MacMini_AI_LAB_Guide">3.1.1.21 Mac Mini 기반 AI LAB 구축 가이드</a></li>
</ul>
</details>


<details close >
  <summary><h3 style="display:inline;">3.2 KDB 산업은행 Paperless</h3></summary>
  <ul>
    <li><a href="./KDB_Paperless_AA_Architecture_Analysis">3.2.1 AA(Application Architect) 관점 아키텍처 분석</a></li>
    <li><a href="./kdb_paperless_edm_ia">3.3.2 KDB Paperless 전자문서관리시스템 메뉴구조(IA) 제안</a></li>
  </ul>
</details>


<details close>
  <summary><h3 style="display:inline;">3.3 MG 계정계 최신화 구축</h3></summary>
  <ul>
    <li><a href="./mg_electronic_banking_required_materials">3.3.1 전자금융 업무 사전 요청 자료 </a></li>
  </ul>
</details>



<details close>
<summary><h3 style="display:inline;">3.1.2 글로벌 뱅킹앱</h3></summary>
<ul>
<li><a href="./IBK_requirements_full_list">3.1.2.1.1 기능 요건 목록</a></li>
<li><a href="./ibk_manpower_plan_review">3.1.2.1.2 인력투입계획 검토 보고서</a></li>
<li><a href="./id_verification_common_service">제안서) 모바일/실물 신분증 통합 진위확인 공통서비스 프로세스</a></li>
<li><a href="./executive_interview_2026">김장관이사 면담 자료</a></li>
<li><a href="./executive_interview_summary_kimjangkwan">김장관이사 면담 자료(요약1)</a></li>
<li><a href="./executive_interview_core_summary_kimjangkwan">김장관이사 면담 자료(요약2)</a></li>
</ul>
</details>

<details>
<summary><h3 style="display:inline;">3.4 메리츠캐피탈</h3></summary>
<ul>
<li><a href="./meritz_rentcar_partner_portal_analysis">3.4.1 메리츠캐피탈 렌터카 제휴처광장 업무 분석 정리</a></li>
<li><a href="./meritz_rentcar_partner_portal_screen_list">3.4.2 예상 화면 목록</a></li>
<li><a href="./meritz_rentcar_partner_portal_process">3.4.3 업무프로세스 구성도</a></li>
<li><a href="./meritz_rentcar_partner_portal_ia">3.4.4 화면구성도IA</a></li>
<li><a href="./meritz_rentcar_partner_portal_architecture">3.4.5 시스템아키텍쳐</a></li>
<li><a href="./web-access-channel-detection">3.4.6 기술검토-웹 접속 채널 판별</a></li>
</ul>
</details>




<h1>4. 자료정리</h1>

<details open>
<summary><h3 style="display:inline;">4.1 자료정리</h3></summary>
<ul>
<li><a href="./Auth_Design_v1.0">4.1.1 비대면채널통합인증구현방안</a></li>
<li><a href="./Auth_Design_v1.1">4.1.2 비대면채널통합인증구현방안1</a></li>
<li><a href="./Auth_Design_v1.2">4.1.3 비대면채널통합인증구현방안2(제미나이)</a></li>
<li><a href="./Auth_Design_v1.3">4.1.4 비대면채널통합인증구현방안3</a></li>
<li><a href="./Auth_Design_v1.4">4.1.5 비대면채널통합인증구현방안4</a></li>
<li><a href="./Auth_Design_v1.4">4.1.5 비대면채널통합인증구현방안4</a></li>
</ul>
</details>

<h1>5. 기타</h1>

<details open>
<summary><h3 style="display:inline;">5.1 여행 임시</h3></summary>
<ul>
<li><a href="./전주_변산반도">5.1.1 전주 + 변산반도 (전북권)</a></li>
<li><a href="./완도힐링여행">5.1.2 완도 힐링 여행</a></li>
<li><a href="./전주_완도">5.1.3 전주(1박) 경유 완도여행</a></li>
<li><a href="./si_project_business_management_guide">5.1.4 사업관리의 하는일</a></li>

<li><a href="./lg_notebook_purchase_comparison_2026-08-27">5.1.6 LG노트북 비교</a></li>
<li><a href="./asus_laptop_comparison_guide_2026-08-27">5.1.7 ASUS노트북 비교</a></li>
<li><a href="./16inch_32gb_high_resolution_lg_asus_comparison_2026-08-27">5.1.8 LG-ASUS노트북 비교</a></li>
<li><a href="./lg_gram_used_laptop_2025_2026_guide">5.1.9 LG 그램 중고 노트북 정리</a></li>
</ul>
</details>
