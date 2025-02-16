### STS(Spring Tool suite) 설치하기
"MicroServer"는 스프링부트 기반이기 때문에 이클립스에 플러그인을 설치하는 대신 STS를 선택하였습니다.  

&nbsp;   
&nbsp;   

#### STS 다운로드 및 설치.  
+ *다운로드 받기 : <a href="https://spring.io/tools" > ( 최신버전 받기 )</a>*


#### JRE 설정    

&nbsp;   
&nbsp;   



#### maven 설정.   
> + STS 설정 열기.  
> maven > UserSettings 클릭.  
<kbd><img width="500" alt="Screenshot 2025-02-16 at 9 10 50 PM" src="https://github.com/user-attachments/assets/360800ed-7aef-4833-a28f-630de7653476" style ="border: 1px solid black;" /></kbd>. 
 
> + Global Setings 클릭.  
> + git clone 한 프로젝트에서 파일 선택 ("clone 경로"/local-resource/config/maven/settings_microserver.xml)
> + open > Apply 클릭.  
<kbd><img width="500" alt="Screenshot 2025-02-16 at 9 16 30 PM" src="https://github.com/user-attachments/assets/e71c942f-1158-448e-9e30-9ff1e5817722" style ="border: 1px solid black;" /></kbd>. 

&nbsp;   
&nbsp;   


> + localRepository 경로 설정 (*메이븐 로컬 리파지토리 경로*)
> + pom.xml 에 설정된  dependency 들이 저장될 로컬 경로를 설정합니다.
> + 디폴트는 홈경로에 설정됩니다.
> + *가이드는 Mac환경이라서 아래와 같이 설정되어 있습니다.*.  
<kbd><img width="1013" alt="Screenshot 2025-02-16 at 9 29 02 PM" src="https://github.com/user-attachments/assets/ea8d9b59-d6d2-4e79-91de-601f04c50773" style ="border: 1px solid black;" /></kbd>. 
> 
<kbd><img width="397" alt="Screenshot 2025-02-16 at 9 36 26 PM" src="https://github.com/user-attachments/assets/2dd6464c-8aca-4a4d-8f38-a4da6388acd9"  style ="border: 1px solid black;" /></kbd>. 


&nbsp;   
&nbsp;   




