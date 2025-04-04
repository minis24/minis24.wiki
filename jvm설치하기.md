# JRE 설치 및 Eclipse 설정 가이드

이 문서는 **MicroServer 프로젝트**에서 사용할 JDK 설치 및 Eclipse에서의 JRE 설정 방법을 안내합니다.  
해당 프로젝트는 Spring Boot 2.7.x 버전을 기반으로 하므로 **JDK 11**을 사용합니다.  
(Spring Boot 3.x 이상은 **JDK 17 이상** 필요)

---

## 1. JDK 다운로드: Adoptium Temurin

**Adoptium Temurin JDK**는 Eclipse 재단에서 배포하는 OpenJDK 빌드입니다. 아래 링크를 통해 사용 중인 운영체제에 맞게 **JDK 11**을 다운로드하세요.

🔗 [Temurin JDK 11 다운로드 페이지](https://adoptium.net/temurin/releases/?os=any&package=jdk&version=11)  

> 💡 *폐쇄망 환경에서는 담당자에게 설치 파일을 요청하세요.*

### 참고: 다운로드 페이지 화면
<img width="500" alt="adoptium temurin 다운로드 사이트" src="https://github.com/Team-Qry/.github/assets/8400461/ccfa2fe6-0295-47c9-8076-892376c58819">

---

## 2. JDK 압축 해제 및 복사

다운로드한 JDK 파일을 적절한 디렉토리에 압축 해제합니다.

### ✅ macOS 예시

M1 Mac 기준, 파일명:  
`OpenJDK11U-jdk_aarch64_mac_hotspot_11.0.22_7.tar.zip`  
압축 해제 후 화면:   
<img width="500" alt="다운로드받은 JDK 파일" src="https://github.com/Team-Qry/.github/assets/8400461/1e2b2812-763a-4b05-94e3-6e1208b29279">

---

### ✅ Windows 예시

**경로 예시:**  
`C:/localDevMicroServer/jdk`  
> 디렉토리 `jdk`를 먼저 생성하고 압축 해제된 폴더를 그 안에 복사합니다.   

<kbd><img width="500" alt="JDK설치" src="https://github.com/user-attachments/assets/c098a2c2-50e5-4b53-98fe-a5de3a29f40d" style ="border: 1px solid black;"/></kbd>  

디렉토리 내부 확인:   
<kbd><img width="500" alt="JDK설치" src="https://github.com/user-attachments/assets/6584ce3d-c074-41b4-8e31-c57938196cbd" style ="border: 1px solid black;"/></kbd>  

---

## 3. Eclipse에서 JRE 설정

Eclipse에서는 각 프로젝트마다 사용할 JDK 버전을 설정할 수 있습니다.  
이번 프로젝트는 JDK 11을 설정합니다.   

1. **Eclipse 실행 → Preferences (환경설정)**  
2. `Java` → `Installed JREs` 선택  
3. `Add...` 버튼 클릭  
4. 설치한 JDK 경로 선택 (예: `C:/localDevMicroServer/jdk/<jdk폴더>`)  
5. 적용 후, 프로젝트의 Java Build Path 설정에서 해당 JRE로 지정.  

> ☑️ **주의:** 반드시 JDK 11을 선택해야 Spring Boot 2.7.x와 호환됩니다.   

---

## 📌 부록: Spring Boot 버전에 따른 JDK 요구 사항

| Spring Boot 버전 | 최소 JDK 버전 |
|------------------|----------------|
| 2.7.x            | JDK 8~11       |
| 3.x 이상         | JDK 17 이상    |

---

이 가이드를 따라 JDK를 설정하면 프로젝트 실행에 문제가 없으며, Eclipse에서의 빌드 및 디버깅이 원활해집니다.









### JRE 설정 
이클립스에서 프로젝트별로 JDK를 다르게 설정할 수 있는데,    
이번 프로젝트는 스프링부트를 2.7.x 버전으로 설치하였으므로, JDK 11버전까지 설정할 수 있다.   
(참고로 스프링부트 3.x버전 부터는 JDK 17이상이 필수이다.)   
최근에 OpenJDK의 다양한 빌드가 있고, 그중에 이클립스 재단에서 나오는 OpenJDK 빌드인 Adoptium Temurin JDK를 설치한다.    
아래를 클릭해서 os 버전에 맞게 다운로드 한 후 이어서 이클립스 JRE 설정을 진행한다.   
<a href="https://adoptium.net/temurin/releases/?os=any&package=jdk&version=11" > ( 다운로드 :: temurin adoptium )</a>   
(프로젝트가 폐쇄망이라서 다운로드가 안되는 경우는 담당자에게 문의바람.).   
&nbsp;
&nbsp;  
<참고: adoptium temurin 사이트>    
<img width="500" alt="adoptium temurin 다운로드 사이트" src="https://github.com/Team-Qry/.github/assets/8400461/ccfa2fe6-0295-47c9-8076-892376c58819">
&nbsp;
&nbsp;

다운로드 받은 jdk 파일을 압축을 해제한 후 적당한 경로에 복사한다.   
M1 맥에서는 OpenJDK11U-jdk_aarch64_mac_hotspot_11.0.22_7.tar.zip 파일인데   
아래의 스샷은 zip파일이 자동으로 압축이 해제된 상태이다.       
<img width="500" alt="다운로드받은 JDK 파일" src="https://github.com/Team-Qry/.github/assets/8400461/1e2b2812-763a-4b05-94e3-6e1208b29279">    
&nbsp;
&nbsp;
윈도우에서는 C:/localDevMicroServer 에 "jdk" 이름으로 디렉토리를 생성한 후 하위에 복사합니다. 
<kbd><img width="500" alt="JDK설치" src="https://github.com/user-attachments/assets/c098a2c2-50e5-4b53-98fe-a5de3a29f40d" style ="border: 1px solid black;"/></kbd>  
&nbsp;
&nbsp;

디렉토리 내부를 보면 다음과 같습니다.   
<kbd><img width="500" alt="JDK설치" src="https://github.com/user-attachments/assets/6584ce3d-c074-41b4-8e31-c57938196cbd" style ="border: 1px solid black;"/></kbd>  



&nbsp;
&nbsp;
