
# MicroServer 소스코드 수신 절차

MicroServer 프로젝트를 개발하려면, GitHub에서 Fork한 리포지토리를 **로컬 저장소(Local Repository)** 로 복제(clone)해야 합니다.  
이 문서는 Windows와 macOS 환경에서 로컬 저장소를 구성하는 방법을 안내합니다.

---

## 🧭 작업 순서 요약

```mermaid
graph TD
    A[디렉토리 생성] --> B[디렉토리 이동]
    B --> C[GitHub에서 clone 주소 확인]
    C --> D[git clone 명령어 실행]
    D --> E[인증 및 복제 완료]
```

---

## 🖼️ 디렉토리 생성 및 이동 (Windows)

1. `C:/` 드라이브 아래에 `projects` 디렉토리를 생성하세요.  
   *(가급적 모든 개발자가 동일한 경로를 사용하는 것을 권장합니다.)*

   <kbd><img width="500" src="https://github.com/user-attachments/assets/b5b11edd-2e35-4b9d-9500-6fe20eab50bb" /></kbd>

2. 터미널(cmd 또는 Git Bash)에서 해당 디렉토리로 이동합니다.

   <kbd><img width="500" src="https://github.com/user-attachments/assets/afabf24e-1406-4e7d-be93-86c0ca5a94bd" /></kbd>

---

## 🔗 GitHub Clone 주소 확인

Fork한 본인 리포지토리의 Git 주소를 확인합니다.

<kbd><img width="300" src="https://github.com/user-attachments/assets/60d3967e-927b-420b-8ca0-00e6fc1e759d" /></kbd>

---

## 💻 git clone 명령어 실행

```bash
git clone https://github.com/your-username/001_microserver.git
```

터미널에 위 명령어를 입력하세요.

<kbd><img width="500" src="https://github.com/user-attachments/assets/c8ef41b1-a418-4c8e-8eb0-14c939f8abbb" /></kbd>

---

### 🔐 계정 인증

- 인증 창이 뜨면 GitHub 계정으로 로그인하세요.  
  <kbd><img width="300" src="https://github.com/user-attachments/assets/c7480910-5106-4967-9055-76df63c2dc11" /></kbd>

- 인증 성공 시 다음과 같은 메시지가 출력됩니다.  
  <kbd><img width="300" src="https://github.com/user-attachments/assets/f8507d92-3db3-40a2-ba0a-eda4f042507a" /></kbd>

- clone이 완료되면 프로젝트 디렉토리가 생성됩니다.  
  <kbd><img width="500" src="https://github.com/user-attachments/assets/92fdf3df-ceae-41b2-9606-ec408c638c8d" /></kbd>

- `C:/projects` 아래에 로컬 저장소가 생성된 것을 확인할 수 있습니다.  
  <kbd><img width="500" src="https://github.com/user-attachments/assets/5b007a64-c2d2-4115-a1f7-ec00da1a2bf3" /></kbd>

---

## 🍎 macOS에서 로컬 저장소 구성

1. 터미널에서 디렉토리를 만들고 이동합니다.

   ```bash
   mkdir -p ~/projects
   cd ~/projects
   ```

   <img width="300" src="https://github.com/user-attachments/assets/e4a3c9ca-0c7a-48ea-a8fa-1fb833313f81" />

   > [!tip]  
   > 이 예시에서는 "temp" 디렉토리를 사용했지만, 실제로는 프로젝트명 디렉토리를 생성하세요.

2. git clone 명령어 실행

   ```bash
   git clone https://github.com/your-username/001_microserver.git
   ```

   <img width="500" src="https://github.com/user-attachments/assets/2cb9f4be-c121-4683-bc0e-2510e041380d" />

---

## 📌 팁 & 권장 사항

- 로컬 저장소의 위치는 팀 전체가 동일한 경로를 사용하는 것이 좋습니다.
- `projects`라는 디렉토리명과 `C:/projects` 또는 `~/projects` 경로는 표준처럼 사용됩니다.
- clone한 후 반드시 정상적으로 복제되었는지 디렉토리 구조와 `.git` 폴더 유무를 확인하세요.

---

이제 로컬 저장소가 준비되었습니다!  
이후 브랜치를 만들고 코딩을 시작하세요. ✨













