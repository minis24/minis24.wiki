STS를 다운받아서 설치하면 JDK 실행환경이 내장되어 있는데.  
우리는 스프링부트 2.7.8 버전에서 프로젝트를 실행하고 있으므로.  
내장된 JDK와 버전이 안맞는 경우가 있으므로 우리가 설치한 Temurin Adoptium 17 버전으로 설정한다.   
참고로 STS 4 를 설치한 경우 JDK 21이 내장되어 있다.   

&nbsp;
&nbsp;


### 설정에서 Installed JREs를 선택한다.   
<kbd> <img width="500" alt="Screenshot 2025-02-23 at 2 29 47 PM" src="https://github.com/user-attachments/assets/9b4053db-b5c1-48e0-abf4-2a8d1d3d9863" style ="border: 1px solid black;"/></kbd>.    

### temurin JDK를 추가하고 선택한다.   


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
*JDK를 다운받아서 설치했던 경로를 설정하면 되는데..우리는 temurin 17 ZIP버전을 받아서 저 위치에 설치하였다.*   
<kbd><img width="500" alt="STS설치" src="https://github.com/user-attachments/assets/7c32da53-de44-41e8-97d5-079a7186c7cd" style ="border: 1px solid black;"/></kbd>   


JRE 이름을 Adoption temurin JDK11로 설정해주었습니다(선택사항).  
<img width="500" alt="JRE 이름설정창" src="https://github.com/Team-Qry/.github/assets/8400461/bcab5648-1831-4583-9b08-9240366c9efb">

체크한 후 Apply and Close 버튼 클릭하여 완료.   
<img width="500" alt="JRE 설정완료" src="https://github.com/Team-Qry/.github/assets/8400461/54b08104-6809-4bce-9625-1479dfcd87b7">.  




