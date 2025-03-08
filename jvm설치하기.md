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
