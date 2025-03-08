### 아래부터는 프로젝트를 임포트 한 후 시도해야합니다.   
> [!important]    
> 오른쪽 메뉴구조에서 *<a href="./프로젝트import" >☕️ (4) 프로젝트 import 하기 </a>* 를 먼저 하세요.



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

> + *윈도우에서는 아래와 같이 설정하세요.*    
> <kbd><img width="600" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/137e1484-8826-4290-97f7-47a5cae374ef"  style ="border: 1px solid black;" /></kbd>.   

&nbsp;   
&nbsp; 

> maven 인스톨 하게 되면 이 경로에 jar 파일이 다운로드 됩니다.   
> <kbd><img width="600" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/72362c20-8b77-4d9a-9753-8c930f2aec3f"  style ="border: 1px solid black;" /></kbd>.   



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

&nbsp;
&nbsp;
> [!important] 참고 개발환경에 따른 경로 설정      
> + 아래와 같이 윈도우/Mac os에 따라 설정.   
> *(경로를 가이드대로 설정하였다면...그대로 복붙하면 됨.)*    

```xml
		<profile>
			<id>local</id>
			<activation></activation>
			<properties>
				<environment>local</environment>
				<!--===================-->
				<!-- 윈도우에서 설정-->
				<!--===================-->
				<project.resourcepath>C:/projects/001_microserver/local-resource</project.resourcepath>
				
				
				<!--===================-->
				<!--Mac OS 에서 설정-->
				<!--===================-->
				<!--<project.resourcepath>Volumes/data/projects/001_microserver/local-resource</project.resourcepath>-->
			</properties>

			<repositories>
				<repository>
					<id>local-repository</id>
					<name>Repository for local repository</name>
					<!--===================-->
					<!--윈도우에서 설정-->
					<!--===================-->
					<url>file://C:\projects\001_microserver\local-resource\lib</url>
					
					<!--===================-->
					<!-- mac os 에서 설정-->
					<!--===================-->
					<!--<url>file:///Volumes/data/projects/microserver/local-resource/lib</url> -->
					<!--<url>file:///Volumes/data/projects/001_microserver/local-resource/lib</url>-->
					<layout>default</layout>
					<!--<snapshotPolicy>always</snapshotPolicy> -->
				</repository>
			</repositories>
		</profile>
```
