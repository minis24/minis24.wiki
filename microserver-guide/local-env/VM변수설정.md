### 아래는 프로젝트를 임포트 한 후 시도해야합니다.   
> [!important]    
> 오른쪽 메뉴구조에서 *<a href="./프로젝트import" >☕️ (4) 프로젝트 import 하기 </a>* 를 먼저 하세요.

&nbsp;   
&nbsp;


이번 설정을 통해 앱 기동시 필요한 정보를 VM Argument로 전달한다.
> 스프링 실행환경(active-profile).  
> 로그백 경로.  
> 실행인스턴스 정보.  

&nbsp;   
&nbsp; 

- 어플리케이션 환경변수(VM Argument) 설정 시작하기 
> + "Boot Dashboard" 에서 "m-admin" 모듈을 우클릭 > "Open Config" 선택.    
> <kbd><img width="300" alt="Screenshot 2025-02-16 at 10 28 39 PM" src="https://github.com/user-attachments/assets/ffe88ff7-29cc-4dc3-89ed-5b70ed8c4ae7" style ="border: 1px solid black;" /></kbd>. 



&nbsp;   
&nbsp;   



> + "Argments Tab" 선택 후 "VM Argments: " 항목에 아래 값 붙여넣기.     
<img width="500" alt="Screenshot 2025-02-16 at 10 29 35 PM" src="https://github.com/user-attachments/assets/a3dba184-3ae5-4e80-add0-ee73b21cc986" />
&nbsp;   
&nbsp;   

> *MAC OS 에서 VM 환경변수*
```java
    -Dspring.profiles.active=local
    -DPROJECT_NAME=m-admin
    -DSERVER.PORT=8443 
    -DRUNNING.MODE=LOCAL 
    -DSERVER.INSTANCE.ID=01 
    -Dproject-dir=/Volumes/data/projects/001_microserver
    -Dlogging.config=file:/Volumes/data/projects/001_microserver/local-resource/config/logback/logback-config.xml
    -Dbase-dir=/Volumes/data/0001_dev/localDevMicroServer
    -Djasypt.encryptor.password=비밀번호를 설정함.   

 ```  

&nbsp;   
&nbsp;  
> *윈도우 에서 VM 환경변수*  
> 이전 단계에서 STS 설치 경로와 Projects (git clone) 경로를 가이드 대로 했을 경우   
> 아래 경로를 그대로 복붙 하면 된다.   
```java
    -Dspring.profiles.active=local
    -DPROJECT_NAME=m-admin
    -DSERVER.PORT=8443 
    -DRUNNING.MODE=LOCAL 
    -DSERVER.INSTANCE.ID=01 
    -Dproject-dir=C:\projects\001_microserver
    -Dlogging.config=file:C:/projects/001_microserver/local-resource/config/logback/logback-config.xml
    -Dbase-dir=C:\localDevMicroServer
    -Djasypt.encryptor.password=비밀번호를 설정함.   

 ```   

|Argument 이름|Argument 값 |설명|
|---|:---|:---|  
|SERVER.PORT|8443|어플리케이션 실행 포트 설정.|
|RUNNING.MODE|LOCAL|실행환경을설정[LOCAL,DEV,PROD].|
|logging.config|file:/[프로젝트경로][/local-resource/config/logback]/logback-config.xml |설정파일위치 : local-resource/config/logback/  |
|spring.profiles.active|환경 프로파일 입력 |스프링부트 실행환경 프로파일 설정.[local,dev,loca2(mac인경우)...]|
|base-dir|[이클립스 실행 디렉토리 경로 설정]| 라이브러리등 경로 설정에 사용.|
|project-dir|[프로젝트 어플리케이션의 디렉토리 경로 설정]|git 프로젝트 경로 기반에 사용|
|jasypt.encryptor.password|[DB접속 비밀번호 암호화설정용 비번.]|yml 파일에서 민감정보 암호화에 사용 |
