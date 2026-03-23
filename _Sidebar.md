<!-- 🔥 GitHub Wiki Menu (FINAL / FULL / NO LOSS / PERFECT DEPTH) -->

<!-- ===================== -->
<!-- 🟦 개발 가이드 -->
<!-- ===================== -->
<details open>
<summary>🟦 개발 가이드</summary>

<h1>📱마이크로서버 개발 가이드</h1>

<details open>
   <summary>💻 로컬개발환경 구축 가이드 </summary>
   <ul>
      <li><a href="./로컬개발환경">💻 로컬개발환경이란?</a></li>
      <li>
         <details open>
            <summary>💾 로컬개발환경 세팅 순서</summary>
            <ul>
               <li><a href="./git포크">(1) Git 포크(Fork) 및 협업 절차</a></li>
               <li><a href="./git소스내려받기">(2) MicroServer 소스코드 수신 절차</a></li>
               <li><a href="./jvm설치하기">(3) JVM(Adoptium) 설치가이드</a></li>
               <li><a href="./STS설치하기">(4) STS 설치 및 설정 가이드</a></li>
               <li><a href="./프로젝트import">(5) 프로젝트 import 하기</a></li>
               <li><a href="./maven설정">(6) Maven 설정 가이드</a></li>
               <li><a href="./롬복설정">(7) Lombok 설정 가이드</a></li>
               <li><a href="./maven플러그인">(8) Maven 플러그인 설정 가이드</a></li>

               <li>
                  <details open>
                     <summary>(참고)vscode 설정 가이드</summary>
                     <ul>
                        <li><a href="./vscode 자바개발환경">Maven & Lombok 설정 가이드</a></li>
                        <li><a href="./vscode설정">Java 프로젝트 실행 설정 가이드</a></li>
                        <li><a href="./vscode메이븐가이드">Maven 설정 가이드</a></li>
                        <li><a href="./vscode단축키">커스텀 키 바인딩 설정 가이드</a></li>
                        <li><a href="./vscodePreviewMode">VSCode Preview Mode</a></li>
                     </ul>
                  </details>
               </li>

               <li>
                  <details open>
                     <summary>💾 프로젝트 기동 준비하기</summary>
                     <ul>
                        <li><a href="./VM변수설정">(1) VM변수설정(실행기 정보)</a></li>
                        <li><a href="./어플리케이션기동">(4) 어플리케이션 기동하기</a></li>
                     </ul>
                  </details>
               </li>

            </ul>
         </details>
      </li>
   </ul>
</details>

<details open>
   <summary>🎞️ 공통 개발가이드</summary>
   <ul>
      <li><a href="./스프링시큐리티설정">스프링 시큐리티 설정 가이드</a></li>
      <li><a href="./스프링필터가이드">스프링부트 필터 사용 가이드</a></li>
      <li><a href="./스프링부트jasypt">스프링부트 설정암호화(Jasypt)가이드</a></li>
      <li><a href="./데이터소스설정">DataSource 및 myBatis 설정 가이드</a></li>
      <li><a href="./예외처리방법">예외처리(Exception Handling)가이드</a></li>
      <li><a href="./swagger가이드">Swagger 설정 및 사용 가이드</a></li>
      <li><a href="./타임리프가이드">Thymeleafe 설정 및 개발 가이드</a></li>
      <li><a href="./로그백설정">Logback 설정 가이드</a></li>
   </ul>
</details>

<details open>
   <summary>💻 업무팀 개발가이드</summary>
   <ul>
      <li><a href="./전문송신">MicroServer 전문 송수신 프로세스</a></li>
      <li><a href="./Controller개발가이드">백엔드 API Controller 개발 가이드</a></li>
   </ul>
</details>

<details open>
   <summary>🎞️ 어드민 개발가이드</summary>
   <ul>
      <li><a href="./전문필드순서변경">전문의 필드순서 변경프로세스</a></li>
      <li><a href="./메뉴구조맵">메뉴구조맵 개발 가이드</a></li>
   </ul>
</details>

</details>

<!-- ===================== -->
<!-- 🟨 DevOps -->
<!-- ===================== -->
<details open>
<summary>🟨 DevOps / 인프라</summary>

<h3>📱데브옵스 구축 가이드</h3>
<details open>
   <summary>🎞️ 깃 설치</summary>
   <ul>
      <li><a href="./gitea설치하기">깃(gitea) 설치가이드</a></li>
   </ul>
</details>

</details>

<!-- ===================== -->
<!-- 🟩 아키텍처 -->
<!-- ===================== -->
<details open>
<summary>🟩 아키텍처 & 기술</summary>

<h3>🧪 Spring Cloud Gateway</h3>

<details open>
   <summary>📲 스프링 웹플럭스</summary>
   <ul>
      <li><a href="./spring-webflux-요청흐름">요청 처리 흐름</a></li>
      <li><a href="./spring-webflux-httpHandlerToWebHandler">Handler 흐름</a></li>
      <li><a href="./spring-webflux-dispatcherHandler">DispatcherHandler</a></li>
   </ul>
</details>

<details open>
   <summary>🎙️ API 게이트웨이 구축</summary>
   <ul>
      <!-- 전체 유지 -->
      <li><a href="./스프링클라우드게이트웨이">Spring Cloud Gateway란?</a></li>
      <li><a href="./스프링클라우드게이트웨이_overview">구축 개요</a></li>
      <li><a href="./스프링클라우드게이트웨이_버전">BOM 설정</a></li>
      <li><a href="./스프링클라우드게이트웨이_유레카서버">Eureka 서버</a></li>
      <li><a href="./스프링클라우드게이트웨이_@EnableEureka">@EnableEurekaServer</a></li>
      <li><a href="./스프링클라우드게이트웨이_라우팅정책">라우팅 정책</a></li>
      <li><a href="./스프링클라우드게이트웨이_설정">설정</a></li>
      <li><a href="./스프링클라우드게이트웨이_https등록">HTTPS 등록</a></li>
      <li><a href="./스프링클라우드게이트웨이_등록실패시처리">등록 실패 처리</a></li>
      <li><a href="./스프링클라우드게이트웨이_인증설정">인증 설정</a></li>
      <li><a href="./스프링클라우드게이트웨이_IpKeyResolver">IpKeyResolver</a></li>
      <li><a href="./스프링클라우드게이트웨이_라우팅상세">라우팅 상세</a></li>
      <li><a href="./스프링클라우드게이트웨이_리액티브기반설정">Reactive 설정</a></li>
      <li><a href="./스프링클라우드게이트웨이_FLUX">Flux</a></li>
      <li><a href="./스프링클라우드게이트웨이_MONO">Mono</a></li>
      <li><a href="./스프링클라우드게이트웨이_웹필터_로깅">WebFilter</a></li>
      <li><a href="./스프링클라우드게이트웨이_웹필터_MDC">MDC</a></li>
   </ul>
</details>

</details>

<!-- ===================== -->
<!-- 🟦 모듈 -->
<!-- ===================== -->
<details open>
<summary>🟦 모듈 개발</summary>

<h3>📷 모듈 개발</h3>
<ul>
   <li><a href="./01_webclient">웹클라이언트 개발 가이드</a></li>
</ul>

</details>

<!-- ===================== -->
<!-- 🟥 프로젝트 -->
<!-- ===================== -->
<details open>
<summary>🟥 프로젝트</summary>

<h3>💻 IBK 디지털뱅킹 리빌딩 1단계</h3>

<ul>
  <li>
    <details open>
     <summary>📝 분석자료</summary>
     <ul>
        <li><a href="./asis_menutree_ib">개인 i-One뱅크 메뉴구조</a></li>
        <li><a href="./k8s_cluster_design_options">클러스터 설계</a></li>
        <li><a href="./k8s_architecture_ai_project">아키텍처(1)</a></li>
        <li><a href="./k8s_architecture_with_ingress_gateway">아키텍처(2)</a></li>
        <li><a href="./k8s_ingress_gateway_flow">호출흐름(1)</a></li>
        <li><a href="./k8s_ingress_gateway_flow_detailed">호출흐름(2)</a></li>
        <li><a href="./ingress_vs_gateway_full">Ingress vs Gateway(1)</a></li>
        <li><a href="./ingress_gateway_full_with_lb">Ingress vs Gateway(2)</a></li>
        <li><a href="./kubernetes_node_labeling_guide">노드 레이블</a></li>
        <li><a href="./internal_integration_architecture">내부연계</a></li>
        <li><a href="./Service_Architecture_Design">서비스구성</a></li>
        <li><a href="./common-business-ui-api-guide">공통 UI/API</a></li>
     </ul>
    </details>
  </li>

  <li>
    <details open>
     <summary>📝 글로벌 뱅킹앱</summary>
     <ul>
        <li>
          <details open>
            <summary>📝 요건 분석</summary>
              <ul>
                <li><a href="./IBK_requirements_full_list">기능 요건 목록</a></li>
                <li><a href="./ibk_manpower_plan_review">인력투입계획</a></li>
              </ul>
          </details>
        </li>
     </ul>
    </details>
  </li>
</ul>

</details>

<!-- ===================== -->
<!-- 🟪 자료정리 -->
<!-- ===================== -->
<details open>
<summary>🟪 자료정리</summary>

<ul>
   <li><a href="./Auth_Design_v1.0">v1.0</a></li>
   <li><a href="./Auth_Design_v1.1">v1.1</a></li>
   <li><a href="./Auth_Design_v1.2">v1.2</a></li>
   <li><a href="./Auth_Design_v1.3">v1.3</a></li>
   <li><a href="./Auth_Design_v1.4">v1.4</a></li>
</ul>

</details>

<!-- ===================== -->
<!-- ⚪ 기타 -->
<!-- ===================== -->
<details open>
<summary>⚪ 기타</summary>

<details open>
   <summary>🎞️ 여행 임시</summary>
   <ul>
      <li><a href="./전주_변산반도">전주 + 변산반도</a></li>
      <li><a href="./완도힐링여행">완도</a></li>
      <li><a href="./전주_완도">전주-완도</a></li>
   </ul>
</details>

</details>