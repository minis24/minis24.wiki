### STS(Spring Tool suite) 설치하기
"MicroServer"는 스프링부트 기반이기 때문에 이클립스에 플러그인을 설치하는 대신 STS를 선택하였습니다.  

&nbsp;   
&nbsp;   

#### STS 다운로드 및 설치.  
+ *다운로드 받기 : <a href="https://spring.io/tools" > ( 최신버전 받기 )</a>*


#### JRE 설정    

&nbsp;   
&nbsp;   



### 아래부터는 프로젝트를 임포트 한 후 시도해야합니다.   
> [!important]    
> 오른쪽 메뉴구조에서 <a href="https://github.com/minis24/minis24/wiki/STS%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8import" > *[4) 프로젝트 import 하기]* 를 먼저 하세요.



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
> <kbd><img width="439" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/1b9ea19c-6141-4212-8308-2fdd9d31e751"  style ="border: 1px solid black;" /></kbd>. 


&nbsp;   
&nbsp;   



> + 멀티모듈 Dependency 경로 설정
> + 어플리케이션 구동에 필요한 공통 라이브러리 모듈의 경로설정입니다.*아래 경로를 참조하세요*.  
> <kbd><img width="263" alt="Screenshot 2025-02-16 at 9 46 48 PM" src="https://github.com/user-attachments/assets/680e7e2c-3d4d-4429-989e-648e6b405f70"  style ="border: 1px solid black;" /></kbd>. 
> <kbd><img width="378" alt="Screenshot 2025-02-16 at 9 47 36 PM" src="https://github.com/user-attachments/assets/db343586-c582-4630-9faa-332f587fe2ee" style ="border: 1px solid black;" /></kbd>. 

> + settings_microserver.xml 파일에 구동되는 환경 별로 경로를 설정해주는데
> + 가이드에서는 local 개발환경을 설정하고 있으므로, 로컬 프로파일의 하위에 "local-resource > lib" 경로를 설정해줍니다.
> + 파일에서 <profile> 위치를 찾아서 이동한 후.     
> + "/Volumes/data/projects/001_microserver/local-resource/lib"부분을 *(위의 모듈경로를 참조해서)* 맞게 고치세요.   
> <kbd><img width="800" alt="Screenshot 2025-02-16 at 9 54 20 PM" src="https://github.com/user-attachments/assets/dfec1357-9faa-46d7-a18b-1fe70c7cbc6e" style ="border: 1px solid black;" /></kbd>. 





