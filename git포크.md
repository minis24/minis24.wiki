
# 🛠️ [Git] 팀 Repository 포크 및 소스 관리 가이드

MicroServer 프로젝트를 로컬개발하기 위해서 소스를 내려받으려면 GitHub 계정과 기본적인 Git 사용법이 필요합니다.
---

## 🪪 GitHub 계정 준비
- 개인 GitHub 계정을 미리 생성하세요.
- 계정이 없다면 👉 [https://github.com/join](https://github.com/join)
---


## 🔀 개발 방식 개요

모든 개발자는 팀의 리포지토리를 **Fork** 떠서 본인 소유의 리포지토리에서 개발한 뒤,  
**PR(Pull Request)** 방식으로 팀 리포지토리에 병합합니다.


## ✅ 권장 브랜치 전략

- `main`: 안정된 배포 브랜치
- `dev`: 개발 브랜치
- `feature/*`: 기능 단위 브랜치 (예: `feature/login-api`)


---

## ✅ 작업 순서 프로세스

```mermaid
graph TD
    A[팀원 초대 수락] --> B[팀 리포지토리 접속]
    B --> C[Repository Fork 생성]
    C --> D[본인 리포지토리 클론]
    D --> E[브랜치 생성 후 개발]
    E --> F[변경사항 커밋 & 푸시]
    F --> G[Pull Request 생성 및 리뷰 요청]
```

---

## 👥 1. 팀원으로 초대 요청 및 수락

1. 관리자가 개발자 GitHub 계정으로 팀 초대
2. 개발자는 이메일에서 **"Accept Invitation"** 클릭  
   <kbd><img width="300" src="https://github.com/user-attachments/assets/a23dc37c-5ce7-47cd-9b8c-dfd130b85fe7" /></kbd>

---




## 📂 2. 팀 Repository 접속

- 리포지토리 주소: [`https://github.com/Team-Qry/001_microserver.git`](https://github.com/Team-Qry/001_microserver.git)  
- 404가 발생한다면, 초대 수락 여부 또는 접근 권한 확인 필요  
  <kbd><img width="500" src="https://github.com/user-attachments/assets/cc963c37-d201-4bb0-ab86-fccb48f8e759" /></kbd>

---

## 🍴 3. 리포지토리 Fork 뜨기

1. 상단 우측 **Fork** 버튼 클릭 → **Create new fork**  
   <kbd><img width="200" src="https://github.com/user-attachments/assets/8af65542-b1b1-40e7-b78d-2f27f8baa8ff" /></kbd>

2. 이름 지정 후 **Create fork** 클릭  
   <kbd><img width="400" src="https://github.com/user-attachments/assets/de4c5396-14d3-49a3-bf8b-f559e83701b7" /></kbd>

3. Fork가 완료되면 내 계정 아래에 동일한 프로젝트가 생성됨  
   <kbd><img width="300" src="https://github.com/user-attachments/assets/c4e79f56-9874-4378-a83f-faf02c5401e6" /></kbd>

---

## 📌 Git 용어 정리

| 용어       | 설명 |
|------------|------|
| **Fork**   | 다른 사용자의 저장소를 내 GitHub 계정으로 복사해 오는 작업입니다. 복사된 저장소는 독립적으로 개발 가능합니다. |
| **Clone**  | GitHub에 있는 원격 저장소를 내 로컬 컴퓨터로 복제하는 작업입니다. |
| **Commit** | 변경 사항을 저장소에 저장하는 작업입니다. 주석을 남겨 변경 이유를 설명합니다. |
| **Push**   | 로컬에서 변경한 내용을 원격 저장소(GitHub)에 반영하는 작업입니다. |
| **Pull Request (PR)** | 변경 내용을 원본 저장소에 반영해달라고 요청하는 작업입니다. 협업 시 리뷰를 통해 병합됩니다. |




---

## 🧪 4. 로컬 개발환경 구성

### 📥 Fork된 리포지토리 클론

```bash
git clone https://github.com/your-username/001_microserver.git
cd 001_microserver
```





### 🌿 브랜치 생성

```bash
git checkout -b feature/내기능
```

---

## 💾 5. 커밋 & 푸시

### 변경사항 저장

```bash
git add .
git commit -m "feat: ~기능 구현"
```

### 원격 저장소 푸시

```bash
git push origin feature/내기능
```

---

## 📬 6. Pull Request 생성

1. GitHub에서 본인 리포지토리 접속
2. "Compare & Pull Request" 버튼 클릭
3. 리뷰어 지정 후 제출

---

## 📝 기타 팁

- 자주 `main` 브랜치 pull 받아 최신 상태 유지하세요.

```bash
git remote add upstream https://github.com/Team-Qry/001_microserver.git
git pull upstream main
```

- 충돌이 발생하면 `rebase` 또는 `merge` 전략으로 해결




## 🙋‍♀️ 협업 시 주의사항

- 항상 최신 코드를 받아오기 위해 Pull을 자주 수행하세요.
- PR 전에는 반드시 커밋 내용을 정리하고 리뷰를 요청하세요.
- 커밋 메시지는 명확하게 작성하세요. (예: `fix: 로그인 오류 수정`)

---





   


