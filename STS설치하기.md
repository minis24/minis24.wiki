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






