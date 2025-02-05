## "MicroServer" 개발 가이드 

> [!tip]
>"MicroServer" 는 스프링부트로 만드는 MSA(MicroServiceArchitecture) 기반의 프레임워크 입니다.   
>백엔드 RestApi를 효율적으로 생성하고, Thymeleaf로 템플릿 레이아웃을 통해 화면을 개발 할 수 있습니다.

#### Restful API 예시
<img width="400" alt="Screenshot 2025-02-05 at 9 43 54 PM" src="https://github.com/user-attachments/assets/8ded15c6-7c92-4464-96c4-cbfbbec97c70" />


#### Thymeleaf 예시 (부트스트랩)
<img width="400" alt="Screenshot 2025-02-05 at 10 04 02 PM" src="https://github.com/user-attachments/assets/5779b446-52a2-4087-be66-29bc06317f72" />






스프링부트 백엔드 API 서버를 효율적으로 개발하기 위한 프레임워크를 제공하고, 
그에 대한 가이드를 제공하는 것이 목적입니다.
이번 페이지에서는 기본적인 스펙과 디렉토리구조, 패키지 구조를 살펴보겠습니다.

### 개발환경
- *JDK 11* <a href="https://adoptium.net/temurin/releases/?os=any&package=jdk&version=11" > ( 다운로드 :: temurin adoptium )</a>
- *Oracle*
- *Spring boot 2.7.8*
- *myBatis 2.3.0*
- *springdoc-openapi-ui 1.7.0*  


<pom.xml 문서 참고>    
```bash
<parent>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-parent</artifactId>
	<version>2.7.8</version>
</parent>
<dependency>
	<groupId>org.mybatis.spring.boot</groupId>
	<artifactId>mybatis-spring-boot-starter</artifactId>
	<version>2.3.0</version>
</dependency>
<dependency>
	<groupId>org.springdoc</groupId>
	<artifactId>springdoc-openapi-ui</artifactId>
	<version>1.7.0</version>
</dependency>
```


### 프로젝트의 디렉토리 구조 
```bash
├── local-resource         : 프로젝트 구동에 필요한 리소스를 관리하기 위한 프로젝트
│   ├── cert
│   │   ├── client.key
│   │   ├── client.pem
│   │   ├── keystore.p12
│   │   ├── rootCA.key
│   │   ├── rootCA.pem
│   │   ├── server.key
│   │   ├── server.pem
│   │   └── truststore.p12
│   ├── config
│   │   ├── application-context
│   │   │   ├── dev
│   │   │   │   └── application-dev.yml
│   │   │   └── local
│   │   │       ├── application-datasource.yml
│   │   │       ├── application-etc.yml
│   │   │       ├── application-firebase.yml
│   │   │       ├── application-jwt.yml
│   │   │       ├── application-kafka.yml
│   │   │       ├── application-local.yml
│   │   │       ├── application-security.yml
│   │   │       ├── application-ssl.yml
│   │   │       └── application-web.yml
│   │   ├── logback
│   │   │   ├── logback-config.xml
│   │   │   ├── logback-dev.properties
│   │   │   ├── logback-local.properties
│   │   │   └── logback-local2.properties
│   │   ├── maven
│   │   │   ├── settings_core.xml
│   │   │   └── settings_microserver.xml
│   │   └── mybatis
│   │       └── mybatis-config.xml
│   ├── lib
│   │   └── com
│   │       └── qry
│   │           ├── gatewayserver
│   │           │   ├── gw-base
│   │           │   │   └── 0.0.1-SNAPSHOT
│   │           │   │       └── gw-base-0.0.1-SNAPSHOT.jar
│   │           │   ├── gw-client
│   │           │   │   └── 0.0.1-SNAPSHOT
│   │           │   │       └── gw-client-0.0.1-SNAPSHOT.jar
│   │           │   └── gw-messenger
│   │           │       └── 0.0.1-SNAPSHOT
│   │           │           └── gw-messenger-0.0.1-SNAPSHOT.jar
│   │           └── microserver
│   │               ├── m-core-base
│   │               │   └── 0.0.1-SNAPSHOT
│   │               │       └── m-core-base-0.0.1-SNAPSHOT.jar
│   │               ├── m-core-external
│   │               │   └── 0.0.1-SNAPSHOT
│   │               │       └── m-core-external-0.0.1-SNAPSHOT.jar
│   │               ├── m-core-swagger
│   │               │   └── 0.0.1-SNAPSHOT
│   │               │       └── m-core-swagger-0.0.1-SNAPSHOT.jar
│   │               ├── m-core-web
│   │               │   └── 0.0.1-SNAPSHOT
│   │               │       └── m-core-web-0.0.1-SNAPSHOT.jar
│   │               └── module-common
│   │                   └── 0.0.1-SNAPSHOT
│   │                       └── module-common-0.0.1-SNAPSHOT.jar
│   └── sw
│       └── firebase
│           └── iphonetestapp-3c827-f310e1553e78.json
│
│
│
├── microserver-admin                 : 어플리케이션(어드민) 개발 프로젝트 
│   ├── Dockerfile-admin              : 도커빌드를 위한 Dockerfile
│   ├── README.md                     : 프로젝트 설명 파일
│   ├── codedeploy                    : AWS 클라우드 환경 배포를 위한 codedeploy 스크립트
│   │   ├── appspec.yml
│   │   └── codedeploy-scripts
│   │       └── after-install.sh
│   ├── env설정
│   │   ├── docke-redis기동명령어
│   │   └── kafka설정
│   │       └── docker-compose.yml
│   ├── jenkinsfile-admin             : jenkins 파이프라인 스크립트 
│   ├── m-admin                       : 어플리케이션(모듈) 프로젝트 
│   │   ├── logs                      : 로그경로
│   │   │   ├── root.2024-03-14.log
│   │   ├── pom.xml
│   │   ├── src
│   │   │   ├── main
│   │   │   │   ├── java
│   │   │   │   │   └── com
│   │   │   │   │       └── qry
│   │   │   │   │           └── microserver
│   │   │   │   │               └── adm
│   │   │   │   │                   ├── Application.java
│   │   │   │   │                   ├── base
│   │   │   │   │                   │   ├── model
│   │   │   │   │                   │   │   └── AdminAbstractVO.java
│   │   │   │   │                   │   └── properties
│   │   │   │   │                   │       └── BaseAdminProperties.java
│   │   │   │   │                   ├── cfg
│   │   │   │   │                   │   └── mybatis
│   │   │   │   │                   │       └── AdminMyBatisConfig.java
│   │   │   │   │                   └── domain
│   │   │   │   │                       ├── FwAdminResourceName.java
│   │   │   │   │                       ├── cod
│   │   │   │   │                       │   ├── controller
│   │   │   │   │                       │   ├── model   
│   │   │   │   │                       │   ├── repository
│   │   │   │   │                       │   └── service
│   │   │   │   │                       ├── mnu
│   │   │   │   │                       │   ├── MnuResourceName.java
│   │   │   │   │                       │   ├── advice
│   │   │   │   │                       │   ├── controller
│   │   │   │   │                       │   ├── exception
│   │   │   │   │                       │   ├── model
│   │   │   │   │                       │   ├── repository
│   │   │   │   │                       │   └── service
│   │   │   │   │                       └── msg
│   │   │   │   └── resources
│   │   │   │       └── mybatis
│   │   │   │           ├── mapper
│   │   │   │           │   └── m-admin
│   │   │   │           │       ├── cod
│   │   │   │           │       │   └── SQLMAP_CODE.xml
│   │   │   │           │       ├── mnu
│   │   │   │           │       │   └── SQLMAP_MNU.xml
│   │   │   │           │       └── msg
│   │   │   │           │           ├── SQLMAP_MSG_COMMON.xml
│   │   │   │           │           ├── SQLMAP_MSG_EACH.xml
│   │   │   │           │           ├── SQLMAP_MSG_FIELD.xml
│   │   │   │           │           ├── SQLMAP_MSG_FIELDGROUP.xml
│   │   │   │           │           └── SQLMAP_MSG_FIELD_MAPPING.xml
│   │   │   │           └── sql-map-config-mybatis.xml


```




### 기본 패키지 구조 
```bash
src
├─ main
│   ├─ java
│   │   └─ com
│   │       └─ qry
│   │           └─ microserver
│   │               └─ adm
│   │                   └─ domain            : 하위에 업무코드별 패키지 생성 
│   │                       └─ msg           : (ex: 전문관리 패키지 생성) 
│   │                          └─ controller : 콘트롤러 패키지 생성
│   │                          └─ service    : 서비스 패키지 생성
│   │                          └─ reposotory : 데이타베이스 접근 패키지 생성
│   │                          └─ model      : DTO(VO) 패키지 생성
```



이어서 이클립스 글로벌 환경설정에 대해 다음 페이지에서 살펴보겠습니다.

