
# 🛠️ GitHub 포크(Fork) 및 개발 가이드

## 📌 Git 용어 정리

| 용어       | 설명 |
|------------|------|
| **Fork**   | 다른 사용자의 저장소를 내 GitHub 계정으로 복사해 오는 작업입니다. 복사된 저장소는 독립적으로 개발 가능합니다. |
| **Clone**  | GitHub에 있는 원격 저장소를 내 로컬 컴퓨터로 복제하는 작업입니다. |
| **Commit** | 변경 사항을 저장소에 저장하는 작업입니다. 주석을 남겨 변경 이유를 설명합니다. |
| **Push**   | 로컬에서 변경한 내용을 원격 저장소(GitHub)에 반영하는 작업입니다. |
| **Pull Request (PR)** | 변경 내용을 원본 저장소에 반영해달라고 요청하는 작업입니다. 협업 시 리뷰를 통해 병합됩니다. |

---

## 🔁 Fork를 이용한 개발 흐름

1. **GitHub 팀 저장소 접속**  
   - 예시: [https://github.com/minis24/minis24](https://github.com/minis24/minis24)

2. **우측 상단의 Fork 버튼 클릭**

   ![Fork 버튼 예시](https://github.com/minis24/minis24/assets/109492899/6e2e93e4-b958-4d45-84a0-4d935a5290e4)

3. **자신의 계정으로 복사된 저장소 확인**
   - 예: `https://github.com/your-username/minis24`

4. **저장소를 로컬로 Clone**
   ```bash
   git clone https://github.com/your-username/minis24.git
   ```

5. **개발 진행 및 커밋, 푸시**
   ```bash
   git add .
   git commit -m "새로운 기능 추가"
   git push origin main
   ```

6. **원본 저장소에 Pull Request 생성**
   - "New Pull Request" 클릭 후, 변경 내용을 작성하여 PR 제출

---

## 💡 참고 이미지

**PR 생성 위치**
![PR 예시](https://github.com/minis24/minis24/assets/109492899/18578df7-b7b5-4d3d-918a-f9f260bf7776)

---

## ✅ 권장 브랜치 전략

- `main`: 안정된 배포 브랜치
- `dev`: 개발 브랜치
- `feature/*`: 기능 단위 브랜치 (예: `feature/login-api`)

---

## 🙋‍♀️ 협업 시 주의사항

- 항상 최신 코드를 받아오기 위해 Pull을 자주 수행하세요.
- PR 전에는 반드시 커밋 내용을 정리하고 리뷰를 요청하세요.
- 커밋 메시지는 명확하게 작성하세요. (예: `fix: 로그인 오류 수정`)

---







본인소유 GitHub 계정이 필요합니다,
계정이 없는 경우 계정을 먼저 생성 한 후 다시 시도하세요.   

개발자별로 git 리파지토리를 fork 뜬 후 PR(Pull Request) 하는 방식입니다.

&nbsp;  
&nbsp; 

순서는 다음과 같습니다.   
> (1) 팀원으로 초대.  
> (2) 팀 repository 접속    
> (3) 팀 repository fork.  
 

 
&nbsp;  
&nbsp; 

#### 팀원으로 초대 요청/수락.  
> (1) 개발자 git 계정을 제출하고, 관리자는 개발자를 팀원으로 초대 합니다.   
> (2) 개발자는 초대 이메일을 수신하면, "Accept Invitation" 버튼을 눌러 초대를 수락합니다.   
> <kbd> <img width="300" alt="Screenshot 2025-02-06 at 4 38 50 PM" src="https://github.com/user-attachments/assets/a23dc37c-5ce7-47cd-9b8c-dfd130b85fe7" style ="border: 1px solid black;" /></kbd>.  



&nbsp;  
&nbsp; 


#### 팀의 git Repository 접속.  
아래의 git 주소에 접속을 시도한다. 404 등, 접속이 안되는 경우 관리자에 문의하세요.   
> [!important]    
> git주소 :  https://github.com/Team-Qry/001_microserver.git.     
> <kbd> <img width="500" alt="Screenshot 2025-02-06 at 4 41 52 PM" src="https://github.com/user-attachments/assets/cc963c37-d201-4bb0-ab86-fccb48f8e759"  style ="border: 1px solid black;" /></kbd>.   



&nbsp;  
&nbsp; 


#### repository fork 뜨기.       
   
> repository에 접속 했으면, "fork" 버튼 > "+ Create new fork" 클릭.     
> <kbd><img width="200" alt="Screenshot 2025-02-06 at 4 55 38 PM" src="https://github.com/user-attachments/assets/8af65542-b1b1-40e7-b78d-2f27f8baa8ff" style ="border: 1px solid black;" /></kbd>.  
> &nbsp;  
> &nbsp;   
> 정보 입력 후 "Create fork" 눌러서 완료.     
> <kbd><img width="400" alt="Screenshot 2025-02-06 at 4 59 47 PM" src="https://github.com/user-attachments/assets/de4c5396-14d3-49a3-bf8b-f559e83701b7"  style ="border: 1px solid black;" /></kbd>.    
>
> &nbsp;  
> &nbsp;   
> fork가 완료 되면, 개발자 계정의 repsitory에 추가가 됩니다.   
> git Repository에 접속한 후 "Code" 탭을 눌러 git 원격 주소를 확인합니다.
> 이제 부터는 이 git repository가 개발자 repository 입니다.  
> <img width="300" alt="Screenshot 2025-02-06 at 5 03 29 PM" src="https://github.com/user-attachments/assets/c4e79f56-9874-4378-a83f-faf02c5401e6" />



&nbsp;
&nbsp;

   


