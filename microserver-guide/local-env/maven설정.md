
# ☕ Maven 설정 가이드

> [!important]  
> 이 가이드는 프로젝트를 Import 한 이후에 진행해야 합니다.  
> 먼저 *[☕ (4) 프로젝트 import 하기](./프로젝트import)* 문서를 참고하세요.

---

## 📌 Maven이란?

**Maven**은 자바 기반 프로젝트의 **의존성 관리**와 **빌드 자동화**를 지원하는 도구입니다.  
마이크로서버 프로젝트는 Maven 기반으로 구성되어 있으며, 다음과 같은 역할을 수행합니다:

- 의존성 라이브러리 관리 (`pom.xml` 파일을 통해)
- 멀티모듈 프로젝트 구성 및 빌드 관리
- 개발환경 프로파일에 따라 다른 설정 지원

---

## 📁 Maven 설정

### 1. STS에서 Maven 설정 열기

> `Preferences > Maven > User Settings`  
> User Settings / Global Settings 경로 지정

<kbd><img width="500" alt="Screenshot 2025-02-16 at 9 10 50 PM" src="https://github.com/user-attachments/assets/360800ed-7aef-4833-a28f-630de7653476" style="border: 1px solid black;" /></kbd>

---

### 2. settings_microserver.xml 지정

> git clone 한 프로젝트 디렉토리에서 설정 파일 선택  
> `"프로젝트경로"/local-resource/config/maven/settings_microserver.xml`

<kbd><img width="500" alt="Screenshot 2025-02-16 at 9 16 30 PM" src="https://github.com/user-attachments/assets/e71c942f-1158-448e-9e30-9ff1e5817722" style="border: 1px solid black;" /></kbd>

---

### 3. Maven 로컬 저장소(localRepository) 경로 설정

> 의존성 라이브러리가 저장될 디렉토리 경로를 설정합니다.  

- **Mac 예시**  
<kbd><img width="1013" alt="Screenshot 2025-02-16 at 9 29 02 PM" src="https://github.com/user-attachments/assets/ea8d9b59-d6d2-4e79-91de-601f04c50773" style="border: 1px solid black;" /></kbd>  
<kbd><img width="439" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/1b9ea19c-6141-4212-8308-2fdd9d31e751" style="border: 1px solid black;" /></kbd>

- **Windows 예시**  
<kbd><img width="600" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/137e1484-8826-4290-97f7-47a5cae374ef" style="border: 1px solid black;" /></kbd>

---

### 4. Maven 인스톨 시 저장 경로 확인

<kbd><img width="600" alt="Screenshot 2025-02-16 at 9 41 51 PM" src="https://github.com/user-attachments/assets/72362c20-8b77-4d9a-9753-8c930f2aec3f" style="border: 1px solid black;" /></kbd>

---

### 5. 멀티모듈 의존성 경로 설정

> 공통 모듈(jar 등)의 경로를 profile에 맞춰 설정합니다.  

<kbd><img width="263" alt="Screenshot 2025-02-16 at 9 46 48 PM" src="https://github.com/user-attachments/assets/680e7e2c-3d4d-4429-989e-648e6b405f70" style="border: 1px solid black;" /></kbd>  
<kbd><img width="378" alt="Screenshot 2025-02-16 at 9 47 36 PM" src="https://github.com/user-attachments/assets/db343586-c582-4630-9faa-332f587fe2ee" style="border: 1px solid black;" /></kbd>

---

### 6. profile 설정 예시 (pom.xml)

아래는 `settings_microserver.xml` 또는 `pom.xml`의 로컬 프로파일 설정 예시입니다.

```xml
<profile>
    <id>local</id>
    <activation></activation>
    <properties>
        <environment>local</environment>
        
        <!-- 윈도우 -->
        <project.resourcepath>C:/projects/001_microserver/local-resource</project.resourcepath>
        
        <!-- Mac -->
        <!-- <project.resourcepath>/Volumes/data/projects/001_microserver/local-resource</project.resourcepath> -->
    </properties>

    <repositories>
        <repository>
            <id>local-repository</id>
            <name>Repository for local repository</name>
            
            <!-- 윈도우 -->
            <url>file://C:/projects/001_microserver/local-resource/lib</url>
            
            <!-- Mac -->
            <!-- <url>file:///Volumes/data/projects/001_microserver/local-resource/lib</url> -->
            <layout>default</layout>
        </repository>
    </repositories>
</profile>
```

---

### 🔍 주요 태그 설명

| 태그 | 설명 |
|------|------|
| `<profile>` | Maven 실행 시 선택할 수 있는 구성 프로파일. 운영/개발 등 상황에 따라 다르게 설정 가능 |
| `<id>` | 해당 프로파일의 고유 식별자 (예: local, dev, prod 등) |
| `<activation>` | Maven이 해당 프로파일을 자동 활성화할 조건 지정 (현재 예시에서는 조건 없음) |
| `<properties>` | Maven에서 사용하는 전역 설정 값들 정의. 변수처럼 사용 가능 |
| `<environment>` | 현재 프로파일이 어떤 환경을 나타내는지 명시하는 용도 (로컬/운영 등) |
| `<project.resourcepath>` | 공통 jar 파일 또는 설정파일을 참조할 경로 지정 |
| `<repositories>` | 외부 또는 로컬 저장소를 추가하여 의존성 jar 파일을 다운로드 받을 위치 지정 |
| `<url>` | repository 경로 설정. `file://` 형식은 로컬 디렉토리를 의미 |

---

## 📚 용어 정리

| 용어 | 설명 |
|------|------|
| Maven | 자바 프로젝트의 빌드 및 의존성 관리 도구 |
| pom.xml | Maven 프로젝트의 핵심 설정 파일. dependency, plugin, build 정보 등 포함 |
| Repository | Maven이 라이브러리를 다운로드하거나 업로드할 수 있는 저장소 |
| localRepository | 사용자 PC 내 로컬 저장소 경로. 의존성 jar 파일이 캐시되어 저장됨 |
| Profile | 환경별 설정 (로컬, 운영 등)을 나누기 위한 설정 블록 |
| settings.xml | Maven의 사용자 설정 파일. 전역적으로 적용됨 |
| settings_microserver.xml | MicroServer 프로젝트 전용 설정 파일 (공통 모듈 등 설정 포함) |

---

🛠 설정이 잘 되었다면 이제 `Maven Install`을 실행하여 프로젝트 의존성 jar 파일을 다운로드하고, 실행 준비를 완료할 수 있습니다.

---



