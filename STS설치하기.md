# 🛠️ STS(Spring Tool Suite) 설치 및 설정 가이드

MicroServer는 **Spring Boot 기반의 MSA 프레임워크**로, 개발 환경 구성 시 IDE로 **Spring Tool Suite(STS)**를 사용하는 것을 권장합니다.  
STS는 Eclipse 기반으로 개발된 Spring 전용 툴이며, 복잡한 플러그인 설치 없이도 Spring 프로젝트를 쉽게 다룰 수 있습니다.

---

## 📁 로컬 디렉토리 구조 설정

Windows 환경 기준으로 아래와 같은 디렉토리 구조를 먼저 준비해 주세요.

```
C:/
└── localDevMicroServer/
    └── workspace/       <- STS의 워크스페이스 폴더로 지정
```

> ✅ **TIP**: 디렉토리 이름과 경로는 예제와 동일하게 설정해 주세요. 개발 가이드나 프로젝트 설정과의 충돌을 피할 수 있습니다.

<kbd><img width="500" alt="디렉토리 생성" src="https://github.com/user-attachments/assets/9bc929bd-2119-48ec-8e27-3791f709d59b" /></kbd>

---

## 📦 STS 다운로드 및 설치

1. 아래 공식 사이트에서 최신 STS 설치 파일을 다운로드하세요.
   - 👉 [STS 다운로드 (Spring 공식 사이트)](https://spring.io/tools)

2. 압축 해제 후 실행 디렉토리로 이동하여 `STS.exe`를 실행합니다.
   <kbd><img width="500" alt="STS 설치" src="https://github.com/user-attachments/assets/5188e286-95c5-4973-9160-87356c5c000b" /></kbd>

3. STS 실행 후, 워크스페이스 디렉토리를 지정합니다.

   - 워크스페이스 경로: `C:/localDevMicroServer/workspace`
   - 설정 후 **Launch** 버튼 클릭

   <kbd><img width="500" alt="워크스페이스 설정" src="https://github.com/user-attachments/assets/96d0972e-bd84-49ae-8929-f202eff9f79c" /></kbd>

4. 아래와 같은 실행 화면이 나타납니다.

   <kbd><img width="500" alt="STS 실행화면" src="https://github.com/user-attachments/assets/4cc89ee8-1a98-436e-b98f-3ef56f0241fc" /></kbd>

---

## ⚙️ JDK 설치 및 STS에 등록

MicroServer는 **JDK 17** 기반으로 개발되므로, JDK를 설치하고 STS에서 등록해야 합니다.

1. Temurin JDK 17 설치
   - 👉 [Temurin JDK 다운로드 (Adoptium)](https://adoptium.net/temurin/releases/?version=17)

2. 설치 위치 예시:  
   `C:/localDevMicroServer/jdk/jdk-17.0.14+7`

3. STS에서 JDK 설정
   - 메뉴: `Window > Preferences > Java > Installed JREs`
   - `Add` 버튼 클릭

   <img width="500" alt="Installed JREs 설정창" src="https://github.com/Team-Qry/.github/assets/8400461/0c550970-39ca-4072-aa69-ac3c1433a0f8">

4. `Standard VM` 선택 후 JDK 경로 지정  
   - `bin` 디렉토리의 상위 디렉토리를 선택해야 합니다.

   <img width="500" alt="JDK 경로 입력" src="https://github.com/Team-Qry/.github/assets/8400461/dd954b4c-4029-4843-930e-c99a8454ad3a">

5. 이름은 예시로 `Adoptium Temurin JDK17` 등으로 지정 후 체크하여 기본 JRE로 설정  
   <img width="500" alt="JRE 설정 완료" src="https://github.com/Team-Qry/.github/assets/8400461/54b08104-6809-4bce-9625-1479dfcd87b7">

---

## 📌 부가 설정 및 팁

- STS 실행이 느릴 경우, STS 실행 파일(`STS.ini`)을 열어 JVM 옵션을 아래처럼 조정할 수 있습니다.
  ```ini
  -Xms1024m
  -Xmx2048m
  -XX:+UseG1GC
  -XX:+UseStringDeduplication
  ```

- STS에서 프로젝트 import 시에는 반드시 **Existing Maven Projects**를 선택해 주세요.

---

## ✅ 요약

| 항목               | 설정값/버전                          |
|--------------------|--------------------------------------|
| IDE                | Spring Tool Suite (STS)             |
| 워크스페이스 경로   | C:/localDevMicroServer/workspace    |
| JDK                | Temurin JDK 17                      |
| Maven              | 프로젝트에 포함된 Wrapper 사용 권장 |
| 실행 메모리 설정   | Xmx: 2048m, GC: G1GC 사용 추천       |

---

> 🧩 다음 단계로는 [프로젝트 소스 내려받기](https://github.com/minis24/minis24/wiki/git소스내려받기) 및 [로컬개발환경 구성](https://github.com/minis24/minis24/wiki/로컬개발환경) 문서를 참고하세요.













### STS(Spring Tool suite) 설치하기
"MicroServer"는 스프링부트 기반이기 때문에 이클립스에 플러그인을 설치하는 대신 STS를 선택하였습니다.  

&nbsp;   
&nbsp;   

윈도우에서는 C:/드라이브에 "localDevMicroServer" 이름으로 디렉토리를 만드세요.   
workspace를 이 디렉토리에 "workspace" 이름으로 설정합니다.   
(가능하면 경로 및 디렉토리 이름은 맞쳐주세요.)   
<kbd><img width="500" alt="디렉토리 생성" src="https://github.com/user-attachments/assets/9bc929bd-2119-48ec-8e27-3791f709d59b" style ="border: 1px solid black;"/></kbd>  
&nbsp;   
&nbsp; 
  

#### STS 다운로드 및 설치.  
아래 경로에서 STS를 다운로드 받은 후 설치하세요.   
+ *다운로드 받기 : <a href="https://spring.io/tools" > ( 최신버전 받기 )</a>*   
아래와 같이 STS가 설치됩니다.      
<kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/5188e286-95c5-4973-9160-87356c5c000b" style ="border: 1px solid black;"/></kbd>

&nbsp;   
&nbsp;  

sts-4.28.1.RELEASE 디렉토리로 들어가면 STS실행파일이 있습니다.   
(바로가기아이콘 생성해서 편한 곳에 놓고 실행하세요.)   
<kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/3ccec569-4c01-4da6-9e4f-62807c291896" style ="border: 1px solid black;"/></kbd>

&nbsp;   
&nbsp;   

STS를 실행합니다. 
> (1) workspace를 설정합니다.   
> <kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/60bf6d4a-2754-4310-8118-cff466d5a6a2" style ="border: 1px solid black;"/></kbd>
&nbsp;   
&nbsp;   
> (2) workspace경로는 C:/localDevMicroServer/workspace로 선택합니다.   
> <kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/96d0972e-bd84-49ae-8929-f202eff9f79c" style ="border: 1px solid black;"/></kbd>   
&nbsp;   
&nbsp;   
> 런치(Launch) 버튼을 눌러 STS실행   
> <kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/ba9a9af8-a7d8-4334-8b3c-92d6e07fdf5e" style ="border: 1px solid black;"/></kbd>   
&nbsp;   
&nbsp; 
> (3) 실행화면   
> <kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/4cc89ee8-1a98-436e-b98f-3ef56f0241fc" style ="border: 1px solid black;"/></kbd>   








#### JRE 설정    

&nbsp;   
&nbsp;   

이클립스 설정에서 JRE 설정창을 오픈한다.      
(설정 > Java > Installed JREs)      

Add. 버튼을 클릭.    
<img width="500" alt="Installed JREs 설정창" src="https://github.com/Team-Qry/.github/assets/8400461/0c550970-39ca-4072-aa69-ac3c1433a0f8">   


     
Standard VM 선택 후 Next 버튼 클릭.     
<img width="500" alt="JDK 타입선택" src="https://github.com/Team-Qry/.github/assets/8400461/05f1a618-3413-4f13-9b4f-89cb14518f28">     

  
JDK 경로 선택   
( bin 디렉토리의 상위 디렉토리를 설정한다.)    
<img width="500" alt="JDK경로입력 창" src="https://github.com/Team-Qry/.github/assets/8400461/dd954b4c-4029-4843-930e-c99a8454ad3a">        

윈도우에서는 "C:/localDevMicroServer/jdk/jdk-17.0.14+7" 경로로 설정한다.
<kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/7c32da53-de44-41e8-97d5-079a7186c7cd" style ="border: 1px solid black;"/></kbd>   


JRE 이름을 Adoption temurin JDK11로 설정해주었습니다(선택사항).  
<img width="500" alt="JRE 이름설정창" src="https://github.com/Team-Qry/.github/assets/8400461/bcab5648-1831-4583-9b08-9240366c9efb">

체크한 후 Apply and Close 버튼 클릭하여 완료.   
<img width="500" alt="JRE 설정완료" src="https://github.com/Team-Qry/.github/assets/8400461/54b08104-6809-4bce-9625-1479dfcd87b7">.  






