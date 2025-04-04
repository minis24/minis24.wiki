## "MicroServer" 프레임워크 

&nbsp;   
&nbsp;  
- 작성중..
금융SI프로젝트를 수행하는데 표준화된 개발프레임워크의 유무는 구현결과물의 완성도에 큰 영향을 끼친다.      
금융SI프로젝트는 금융사별로 유사한 처리프로세스와 보안인증 및 솔루션이 사용되므로 중복개발을 방지하고
업무개발에 전념할 수 있어 효율성이 높아질 수 밖에 없다. 

"MicroServer"는 금융SI프로젝트를 수행하는데 필요한 로컬개발환경과 개발서버 환경을 표준화하여 제공하고   
미리 구현된 공통업무기능을 라이브러리로 제공하여 프로젝트 개발 효율을 지속적으로 높이기 위한 개발프레임워크 이다.   
또한 전행표준인터페이스인 ***MCA/EAI/FEP*** 와 전문을 중계할수 있도록 전문레이아웃, 전문 수/발신 기능을 제공합니다.   

다음에서 로컬개발환경을 구축하고, 업무개발에 필요한 항목을 찾아서 참조하세요.   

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









