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
이클립스 설정에서 JRE 설정창을 오픈한다.      
(설정 > Java > Installed JREs)      

Add. 버튼을 클릭.    
<img width="500" alt="Installed JREs 설정창" src="https://github.com/Team-Qry/.github/assets/8400461/0c550970-39ca-4072-aa69-ac3c1433a0f8">   


     
Standard VM 선택 후 Next 버튼 클릭.     
<img width="500" alt="JDK 타입선택" src="https://github.com/Team-Qry/.github/assets/8400461/05f1a618-3413-4f13-9b4f-89cb14518f28">     

  
JDK 경로 선택   
( bin 디렉토리의 상위 디렉토리를 설정한다.)    
<img width="500" alt="JDK경로입력 창" src="https://github.com/Team-Qry/.github/assets/8400461/dd954b4c-4029-4843-930e-c99a8454ad3a">     


JRE 이름을 Adoption temurin JDK11로 설정해주었습니다(선택사항).  
<img width="500" alt="JRE 이름설정창" src="https://github.com/Team-Qry/.github/assets/8400461/bcab5648-1831-4583-9b08-9240366c9efb">

체크한 후 Apply and Close 버튼 클릭하여 완료.   
<img width="500" alt="JRE 설정완료" src="https://github.com/Team-Qry/.github/assets/8400461/54b08104-6809-4bce-9625-1479dfcd87b7">.  
